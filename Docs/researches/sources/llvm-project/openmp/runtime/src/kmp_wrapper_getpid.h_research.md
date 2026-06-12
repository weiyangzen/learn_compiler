# Research: sources/llvm-project/openmp/runtime/src/kmp_wrapper_getpid.h

## Purpose
This header normalizes process and thread ID access across supported operating systems. It ensures `getpid()` or `_getpid()` is available and defines `__kmp_gettid()` for platform-specific thread identity.

## Important APIs/data structures
The primary API is the macro `__kmp_gettid()`. On Windows the header aliases `getpid` to `_getpid` and, for MSVC compatibility, typedefs `pid_t` as `int`. Unix variants map `__kmp_gettid()` to APIs such as `pthread_mach_thread_np`, `pthread_getthreadid_np`, `_lwp_self`, `getthrid`, `pthread_self`, `find_thread`, `syscall(SYS_gettid)`, or finally `getpid()`.

## Control flow
All behavior is selected at preprocessing time. The header includes the correct system headers for Unix, Windows, and platform subfamilies, then emits an error for unsupported operating systems.

## Dependencies
It depends on platform macros such as `KMP_OS_UNIX`, `KMP_OS_WINDOWS`, `KMP_OS_DARWIN`, `KMP_OS_FREEBSD`, `KMP_OS_AIX`, and related OS feature macros from the runtime configuration. It includes system headers including `<sys/syscall.h>`, `<sys/types.h>`, `<unistd.h>`, `<pthread.h>`, `<pthread_np.h>`, `<lwp.h>`, `<OS.h>`, or `<process.h>` depending on target.

## Integration points
Runtime diagnostics, tracing, and thread bookkeeping code can include this wrapper instead of scattering OS-specific thread ID conditionals. The wrapper also supports the debug and tracing code that reports process/thread IDs.

## Risks
The fallback to `getpid()` loses per-thread identity if no thread-ID API is found. The TODO notes that storing IDs in `pid_t` and printing them with `%d` may be unsafe on platforms where `pid_t` is wider or differently signed. `pthread_self()` may not be numerically equivalent to an OS thread ID on all platforms.

## Test/build signals
Platform builds should verify the selected branch compiles on each supported OS. Runtime logging tests can check that `__kmp_gettid()` changes across threads where the platform supports real thread IDs. Compiler warnings around `pid_t` formatting remain useful signals for the TODO area.
