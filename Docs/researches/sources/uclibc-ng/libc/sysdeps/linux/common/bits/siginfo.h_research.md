# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/siginfo.h

## Purpose
Defines common Linux/uClibc signal information ABI for use behind the public header guarded by `_SIGNAL_H. In this subset it supplies siginfo_t`, `sigevent`, `sigval_t`, and signal code enumerations.

## Important APIs/Data Structures
Important extracted symbols include `sigval`, `siginfo`, `sigevent`, `__have_sigval_t`, `__have_siginfo_t`, `__SI_MAX_SIZE`, `__SI_PAD_SIZE`, `si_pid`, `si_uid`, `si_timerid`, `si_overrun`, `si_status`, `si_utime`, `si_stime`, `si_value`, `si_int`, and 60 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`!defined _SIGNAL_H && !defined __need_siginfo_t \`, `(!defined __have_sigval_t \`, `(!defined __have_siginfo_t \`, `__WORDSIZE == 64`, `(defined _SIGNAL_H || defined __need_sigevent_t) \`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<bits/wordsize.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

