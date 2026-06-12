# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/cmathcalls.h

## Purpose
Defines common Linux/uClibc C++ math declarations for use behind the corresponding public header. In this subset it supplies C++-aware complex/math declaration macro expansion.

## Important APIs/Data Structures
Important extracted symbols include `_Mdouble_complex_`.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_COMPLEX_H`, `__USE_GNU`, `defined __GNUC__ && !__GNUC_PREREQ (2`, `97) && defined __OPTIMIZE__`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

