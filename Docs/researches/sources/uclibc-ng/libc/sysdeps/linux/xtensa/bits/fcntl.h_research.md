# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/fcntl.h

## Purpose

Provides Xtensa/Linux-specific open, fcntl, and flock constants and structures.

## Important APIs/Data Structures

Defines `O_*`, `F_*`, `FD_*`, lock command constants, `struct flock`, and `struct flock64`, with feature-test gated GNU/XOpen extensions and inclusion of generic `bits/fcntl-linux.h`.

## Control Flow

No runtime flow exists. Feature-test macros decide which constants and prototypes are visible to users.

## Dependencies

Depends on `<sys/types.h>`, optional `<bits/uio.h>`, and Linux fcntl ABI values.

## Integration Points

Integrated with `<fcntl.h>`, open/fcntl wrappers, file locking, and applications compiled against uClibc-ng on Xtensa.

## Risks

Constants must match the kernel ABI. A wrong flag value causes silent behavioral changes in `open`/`fcntl` calls.

## Test/Build Signals

Signals are header compile tests under different feature macros and runtime file open/lock tests against the Linux kernel.
