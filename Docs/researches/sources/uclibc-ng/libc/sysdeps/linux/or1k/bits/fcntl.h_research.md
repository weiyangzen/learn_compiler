# Research: sources/uclibc-ng/libc/sysdeps/linux/or1k/bits/fcntl.h

## Purpose
Provides OpenRISC 1000 Linux-specific `<bits/...>` ABI constants, types, or feature declarations included by public libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `and 74 more; structures flock`, `flock64`, `iovec; entry points or functions sync_file_range`, `vmsplice`, `splice`, `tee`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<sys/types.h>`, `<bits/uio.h>`, `<bits/fcntl-linux.h>`.

## Dependencies
direct includes `<sys/types.h>`, `<bits/uio.h>`, `<bits/fcntl-linux.h>; the or1k` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
