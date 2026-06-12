# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/resource.h

## Purpose
Defines common Linux/uClibc resource-limit ABI for use behind the public header guarded by `_SYS_RESOURCE_H. In this subset it supplies rlimit`, `rusage`, `RLIMIT_*`, and priority/usage constants.

## Important APIs/Data Structures
Important extracted symbols include `__rlimit_resource`, `rlimit`, `rlimit64`, `__rusage_who`, `timeval`, `rusage`, `__priority_which`, `__rlim_t`, `__rlim64_t`, `RLIMIT_CPU`, `RLIMIT_FSIZE`, `RLIMIT_DATA`, `RLIMIT_STACK`, `RLIMIT_CORE`, `RLIMIT_RSS`, `RLIMIT_NOFILE`, and 25 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_SYS_RESOURCE_H`, `__USE_FILE_OFFSET64`, `__USE_LARGEFILE64`, `__USE_GNU`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<bits/types.h>`, `<bits/time.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

