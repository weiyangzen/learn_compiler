# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/posix2_lim.h

## Purpose
Defines common Linux/uClibc POSIX.2 limits for use behind the corresponding public header. In this subset it supplies utility and regex limit constants.

## Important APIs/Data Structures
Important extracted symbols include `_BITS_POSIX2_LIM_H`, `_POSIX2_BC_BASE_MAX`, `_POSIX2_BC_DIM_MAX`, `_POSIX2_BC_SCALE_MAX`, `_POSIX2_BC_STRING_MAX`, `_POSIX2_COLL_WEIGHTS_MAX`, `_POSIX2_EXPR_NEST_MAX`, `_POSIX2_LINE_MAX`, `_POSIX2_RE_DUP_MAX`, `_POSIX2_CHARCLASS_NAME_MAX`, `BC_BASE_MAX`, `BC_DIM_MAX`, `BC_SCALE_MAX`, `BC_STRING_MAX`, `COLL_WEIGHTS_MAX`, `EXPR_NEST_MAX`, and 3 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_BITS_POSIX2_LIM_H`, `BC_BASE_MAX`, `BC_DIM_MAX`, `BC_SCALE_MAX`, `BC_STRING_MAX`, `COLL_WEIGHTS_MAX`, `EXPR_NEST_MAX`, `LINE_MAX`, and 1 more), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

