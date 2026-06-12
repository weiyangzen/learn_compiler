# Research: sources/uclibc-ng/libc/sysdeps/linux/common/cmsg_nxthdr.c
## Purpose
Implements uClibc support code for ancillary-message traversal.

## Important APIs/Data Structures
The exported symbols are ordinary C functions or weak hooks rather than simple `_syscallN` macro expansions.
Notable symbols/macros detected in this file:
- `__cmsg_nxthdr`
- `cmsghdr`
- `msghdr`

## Control Flow
Runtime flow validates the current control-message header, advances by `CMSG_ALIGN(cmsg_len)`, then checks the result against message control-buffer bounds before returning the next header or `NULL`.

## Dependencies
- `features.h`
- `stddef.h`
- `sys/socket.h`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `libc_hidden_def(__cmsg_nxthdr)`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
