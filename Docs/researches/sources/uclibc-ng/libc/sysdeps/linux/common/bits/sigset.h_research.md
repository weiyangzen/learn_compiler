# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/sigset.h

## Purpose
Defines common Linux/uClibc signal set ABI for use behind the public header guarded by `_SIGNAL_H`. In this subset it supplies `__sigset_t` layout and internal set manipulation helpers.

## Important APIs/Data Structures
Important extracted symbols include `sigaction`, `__sig_atomic_t`, `_SIGSET_H_types`, `_SIGSET_NWORDS`, `_SIGSET_H_fns`, `_EXTERN_INLINE`, `__sigmask`, `__sigword`, `__sigemptyset`, `__sigfillset`, `__sigisemptyset`, `__sigandset`, `__sigorset`, `__SIGSETFN`, `__sigismember`, `__sigaddset`, and 4 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_SIGSET_H_types`, `defined(__mips__)`, `!defined _SIGSET_H_fns && defined _SIGNAL_H`, `_EXTERN_INLINE`, `defined __GNUC__ && __GNUC__ >= 2`, `__USE_GNU`, `__USE_EXTERN_INLINES`, `_LIBC`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

