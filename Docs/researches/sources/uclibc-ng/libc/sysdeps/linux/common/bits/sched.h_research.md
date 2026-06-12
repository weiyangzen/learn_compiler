# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/sched.h

## Purpose
Defines common Linux/uClibc scheduler ABI for use behind the corresponding public header. In this subset it supplies `sched_param`, CPU set helpers, clone flags, and scheduler constants.

## Important APIs/Data Structures
Important extracted symbols include `sched_param`, `__sched_param`, `SCHED_OTHER`, `SCHED_FIFO`, `SCHED_RR`, `SCHED_BATCH`, `SCHED_IDLE`, `SCHED_DEADLINE`, `SCHED_RESET_ON_FORK`, `CSIGNAL`, `CLONE_VM`, `CLONE_FS`, `CLONE_FILES`, `CLONE_SIGHAND`, `CLONE_PTRACE`, `CLONE_VFORK`, and 34 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`__need_schedparam`, `_SCHED_H`, `__USE_GNU`, `!defined __defined_schedparam \`, `defined _SCHED_H && !defined __cpu_set_t_defined`, `__GNUC_PREREQ (2`, `91)`, `0 /* in uClibc we use macros */`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<stdlib.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

