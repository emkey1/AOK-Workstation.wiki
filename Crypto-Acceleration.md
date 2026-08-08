# Crypto acceleration

Emulating a cipher instruction by instruction is slow. iSH-AOK can run one
host-native instead: the guest asks the emulator to do the work through a
private syscall and the emulator runs it at full host speed. On an A10X iPad
that takes ChaCha20 from about 8.8 MB/s to about 19 MB/s, which is the cipher
ssh and scp use.

**Nothing uses it automatically.** Two separate pieces have to be in place, and
the second one is the one people miss:

1. **The Settings toggle**, *Enable Crypto Accel*. This enables the syscall.
   Off by default.
2. **The OpenSSL provider**, a small shared library installed *inside your root
   filesystem*. This is what actually routes OpenSSL's ciphers to the syscall.

The toggle alone accelerates nothing, because with no provider installed
nothing in the guest is asking. If the toggle is on and you see no difference,
this is almost certainly why.

## Install

Since iSH-AOK 547 the provider and its installer ship in the app, at
`/AOK/tools/crypto`:

```sh
sudo sh /AOK/tools/crypto/install-crypto-accel.sh
```

That builds the provider inside your root, installs it where OpenSSL looks for
modules, wires it into `openssl.cnf`, and then proves it worked by timing
ChaCha20 with and without it. If those two timings come back equal the provider
loaded but declined, which almost always means the Settings toggle is off.

It needs a C compiler and the OpenSSL development headers:

```sh
apk add build-base openssl-dev          # Alpine
apt install build-essential libssl-dev  # Debian, Devuan, Ubuntu
pacman -S base-devel openssl            # Arch
```

`--dry-run` shows the exact diff and changes nothing, `--uninstall` reverses
everything, `-v` narrates each step.

Programs read `openssl.cnf` at startup, so restart anything long-running.
For ssh that means restarting `sshd` so new connections are accelerated.

## Verify

```sh
openssl list -providers
```

should show both `default` and `ish`. Then compare directly against a run with
the provider bypassed:

```sh
openssl speed -evp chacha20 -seconds 3
OPENSSL_CONF=/dev/null openssl speed -evp chacha20 -seconds 3
```

To confirm ssh itself picked it up, look for the module inside a live session
process: `grep -l ish.so /proc/*/maps`.

## What is accelerated

| Algorithm | Accelerated | Used by |
|---|---|---|
| AES-256-GCM | yes | TLS (https), `ssh -c aes256-gcm@openssh.com` |
| ChaCha20 (raw stream) | yes | ssh, scp, sftp |
| ChaCha20-Poly1305 (AEAD) | no, deliberately | TLS (https) |
| Everything else | no | disk tools |

"Accelerated" here means "routed to the host", which is not the same as
"faster" -- see the measurements below before enabling either.

ChaCha20 is the one that can pay off, because OpenSSH's default cipher
`chacha20-poly1305@openssh.com` computes its stream with libcrypto's raw
ChaCha20 and does the Poly1305 authentication in its own code. The raw stream
is the accelerated half.

ChaCha20-Poly1305 as a single AEAD is deliberately not registered. The
implementation does not reproduce the call sequence OpenSSL's TLS record layer
uses, and it fails with a bad record MAC rather than declining cleanly, so
registering it broke every TLS 1.3 connection negotiating
`TLS_CHACHA20_POLY1305_SHA256`. A provider is selected by property and cannot
fall back once chosen, so there is no safe way to offer it partially. TLS keeps
using OpenSSL's own implementation and works normally.

## Which guests

**arm64 and riscv64 only.** On i386 and amd64 guests the syscall raises SIGSYS
by design and the installer refuses to run: those guests already execute these
ciphers at reasonable speed.

## Is it safe to leave installed

Yes. The provider declines anything it cannot accelerate, and `openssl.cnf`
requests it as a preference (`?provider=ish`) rather than a requirement, so
OpenSSL quietly uses its own code for everything else. With the toggle off the
self-test fails and the provider declines everything, which is just the
unaccelerated behaviour.

The installer is careful with `openssl.cnf` because breaking that file breaks
every OpenSSL program on the system, ssh included. It never edits the live
file: it builds a candidate, checks the candidate still has a working default
provider, RNG and digests, and only then moves it into place, keeping a backup
at `openssl.cnf.ish-accel.bak` and restoring it automatically if the installed
file fails the same checks.

If you ever hand-edit that file, know this: in an OpenSSL config a section
declared a second time **replaces** the first rather than merging into it.
Appending a `[provider_sect]` listing only `ish` therefore silently drops the
default provider and takes the RNG down with it. The stock config warns about
this in a comment, and the installer edits existing sections in place instead.

## Measure before you enable it: it is usually a loss

Two devices, same source, 64 MiB `scp`, cipher pinned, arms interleaved,
median of 3:

| cipher | A10X stock | A10X accel | M4 stock | M4 accel |
|---|---|---|---|---|
| chacha20-poly1305 | 4.11 | **5.53** (1.35x) | **32.36** | 29.82 (0.92x) |
| aes256-gcm | **9.58** | 9.31 (0.97x) | **50.72** | 28.07 (0.55x) |

A10X = iPad Pro 12.9" 2nd gen over Lightning, M4 = iPad Pro 11" over USB-C.

**The accelerator is syscall-bound, not crypto-bound.** The host runs
AES-256-GCM at about 742 MB/s, but one syscall per 16 KiB record delivers only
24 MB/s on the A10X and 54 MB/s on the M4. Almost none of that is the cipher;
it is the round trip and the walk over guest memory, and since that cost is
itself emulated, the ceiling scales with the device.

So acceleration wins exactly when the guest's emulated cipher is slower than
the accelerator's ceiling on that device:

| case | emulated | accel ceiling | outcome |
|---|---|---|---|
| A10X chacha20 | 8.9 | 21.9 | win, 2.1x |
| A10X aes-256-gcm | 22.5 | 24.3 | wash |
| M4 chacha20 | 126 | 98.7 | loss |
| M4 aes-256-gcm | 255 | 54.0 | heavy loss |

Practically:

- **The fastest setup on both devices is `aes256-gcm` with the accelerator
  off**: 9.58 MB/s on the A10X, 50.72 on the M4. Put
  `Ciphers aes256-gcm@openssh.com` in `~/.ssh/config`.
- **Leave the accelerator off on modern hardware.** On the M4 it costs 8% on
  ChaCha20 and 45% on AES-256-GCM.
- Enable it on an old device that must use ChaCha20. That is about it.

Measure your own hardware before trusting the numbers. The rule above transfers
better than the figures do.

## Where the code lives

| Path | What |
|---|---|
| `kernel/ish_accel.c` | the syscall, guest ABI, buffer walking |
| `kernel/ish_accel_crypto.c` | host-native ChaCha20 and Poly1305 |
| `opt/AOK/tools/crypto/ish_provider.c` | the OpenSSL provider, built in-guest |
| `opt/AOK/tools/crypto/install-crypto-accel.sh` | the installer |
| `opt/AOK/docs/crypto-accel.md` | this page, as shipped at `/AOK/docs` |
