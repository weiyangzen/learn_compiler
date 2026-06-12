# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/errno.h

## Purpose
Defines common Linux/uClibc errno storage declarations for use behind the corresponding public header. In this subset it supplies libc errno access declaration and TLS/global selection.

## Important APIs/Data Structures
Important extracted symbols include `ENOTSUP`, `ECANCELED`, `EOWNERDEAD`, `ENOTRECOVERABLE`, `errno`, `EDOM`, `EILSEQ`, `ERANGE`.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_ERRNO_H`, `ENOTSUP`, `ECANCELED`, `EOWNERDEAD`, `__ASSEMBLER__`, `__UCLIBC_HAS_THREADS__`, `!defined _ERRNO_H && defined __need_Emath`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<linux/errno.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

