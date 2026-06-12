# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/getopt_int.h

## Purpose
Defines common Linux/uClibc getopt internals for use behind the corresponding public header. In this subset it supplies internal getopt parser state and helper declarations.

## Important APIs/Data Structures
Important extracted symbols include `option`, `_getopt_data`, `_GETOPT_INT_H`, `_GETOPT_DATA_INITIALIZER`.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_GETOPT_INT_H`, `defined _LIBC && defined USE_NONOPTION_FLAGS`, `0 /* first is static on uClibc`, `the others not used */`, `defined __UCLIBC_HAS_GNU_GETOPT__ || defined __UCLIBC_HAS_GETOPT_LONG__`, `__need_getopt`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

