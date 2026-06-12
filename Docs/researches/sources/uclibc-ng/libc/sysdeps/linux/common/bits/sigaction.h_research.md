# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/sigaction.h

## Purpose
Defines common Linux/uClibc signal action ABI for use behind the public header guarded by `_SIGNAL_H`. In this subset it supplies `struct sigaction` flags and handler layout.

## Important APIs/Data Structures
Important extracted symbols include `kernel_sigaction`, `sigaction`, `sa_handler`, `sa_sigaction`, `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_ONSTACK`, `SA_RESTART`, `SA_NODEFER`, `SA_RESETHAND`, `SA_INTERRUPT`, `SA_NOMASK`, `SA_ONESHOT`, `SA_STACK`, `SIG_BLOCK`, and 2 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_SIGNAL_H`, `__USE_POSIX199309`, `defined __USE_UNIX98 || defined __USE_MISC`, `__USE_MISC`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

