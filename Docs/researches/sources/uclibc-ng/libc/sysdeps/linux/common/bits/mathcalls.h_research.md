# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/mathcalls.h

## Purpose
Defines common Linux/uClibc libm declarations for use behind the corresponding public header. In this subset it supplies macro-expanded math function declarations.

## Important APIs/Data Structures
Important extracted symbols include none extracted.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_MATH_H`, `defined _LIBC && defined _Mlong_double_`, `defined _LIBC && defined _Mfloat_`, `defined __USE_GNU`, `defined __USE_MISC || defined __USE_XOPEN_EXTENDED || defined __USE_ISOC99`, `__USE_ISOC99`, `defined __USE_MISC || defined __USE_XOPEN || defined __USE_ISOC99`, `__USE_MISC`, and 6 more), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

