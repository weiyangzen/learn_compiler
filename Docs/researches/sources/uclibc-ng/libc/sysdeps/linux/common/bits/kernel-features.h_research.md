# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/kernel-features.h

## Purpose
Defines common Linux/uClibc kernel feature detection for use behind the corresponding public header. In this subset it supplies kernel-version-derived syscall and behavior feature macros.

## Important APIs/Data Structures
Important extracted symbols include `__LINUX_KERNEL_VERSION`, `__ASSUME_GETCWD_SYSCALL`, `__ASSUME_POLL_SYSCALL`, `__ASSUME_REALTIME_SIGNALS`, `__ASSUME_PREAD_SYSCALL`, `__ASSUME_PWRITE_SYSCALL`, `__ASSUME_LCHOWN_SYSCALL`, `__ASSUME_SETRESUID_SYSCALL`, `__ASSUME_SIOCGIFNAME`, `__ASSUME_MSG_NOSIGNAL`, `__ASSUME_NEW_GETRLIMIT_SYSCALL`, `__ASSUME_TRUNCATE64_SYSCALL`, `__ASSUME_MMAP2_SYSCALL`, `__ASSUME_STAT64_SYSCALL`, `__ASSUME_32BITUIDS`, `__ASSUME_SETRESGID_SYSCALL`, and 45 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`defined __mips__`, `__LINUX_KERNEL_VERSION >= 131584`, `__LINUX_KERNEL_VERSION >= 131398`, `__LINUX_KERNEL_VERSION >= 131408`, `__LINUX_KERNEL_VERSION >= 131584 && !defined __sparc__`, `__LINUX_KERNEL_VERSION >= 131865 && defined __i386__`, `__LINUX_KERNEL_VERSION >= 131871 && defined __i386__`, `__LINUX_KERNEL_VERSION >= 131874 && defined __i386__`, and 53 more), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<sgidefs.h>`, `<linux/version.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

