# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/getopt.h

## Purpose
Defines common Linux/uClibc getopt public declarations for use behind the public header guarded by `_GETOPT_H. In this subset it supplies getopt`, `getopt_long`, and option descriptor declarations.

## Important APIs/Data Structures
Important extracted symbols include `option`, `because`, `_GETOPT_H`, `no_argument`, `required_argument`, `optional_argument`.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_GETOPT_H`, `__need_getopt`, `defined __UCLIBC_HAS_GETOPT_LONG__`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<features.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

