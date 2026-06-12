# Research: sources/rust/src/ci/docker/scripts/qemu-bare-bones-addentropy.c

## Purpose
This small C utility feeds bytes from stdin into Linux kernel entropy accounting, intended for bare-bones QEMU environments that need usable randomness.

## Important APIs/Data Structures
`struct entropy` contains `ent_count`, `size`, and a 2048-byte buffer. It uses `/dev/random` and the `RNDADDENTROPY` ioctl from `<linux/random.h>`.

## Control Flow
The program opens `/dev/random` read-write, reads stdin chunks up to 2048 bytes, sets entropy count to `n * 8`, and calls `ioctl(random_fd, RNDADDENTROPY, &buf)` for each chunk. It reports ioctl failures with `perror` but continues.

## Dependencies
It depends on Linux random-device APIs, sufficient privilege for `RNDADDENTROPY`, and stdin data supplied by the caller.

## Integration Points
QEMU-based Rust CI scripts can compile and run it to unblock tests or boot flows that need entropy.

## Risks
The program trusts stdin as full entropy by setting 8 bits per byte. It uses `assert` for `/dev/random` open failure, which can abort without a controlled error message if assertions are enabled.

## Test/Build Signals
Signals are successful compilation on Linux and no `failed to add entropy` output when run with privileges.
