# Research: sources/newlib-cygwin/config/futex.m4

## Purpose
`config/futex.m4` detects and controls Linux futex support for targets that can use `SYS_gettid`, `SYS_futex`, and NPTL pthread behavior.

## Important APIs/data structures
It defines `GCC_LINUX_FUTEX([if-enabled])`. The main state is `enable_linux_futex`, controlled by `--enable-linux-futex` and target pattern matching.

## Control flow
For Linux-like targets, the macro parses the option. In automatic mode it tries to link syscalls, then probes pthread behavior with `pthread_tryjoin_np`; if not cross-compiling it may warn based on `getconf GNU_LIBPTHREAD_VERSION`. Explicit `yes` requires syscall link success. When enabled, it expands the caller-supplied action.

## Dependencies
It depends on Autoconf link tests, `<sys/syscall.h>`, `syscall`, pthread APIs, optional `-lpthread`, and `getconf` for runtime host checks.

## Integration points
Runtime libraries use the macro to conditionally enable futex-backed synchronization paths or define related build variables.

## Risks
Compile/link checks do not guarantee the runtime kernel supports the syscalls. Cross builds cannot run NPTL checks and may default based on limited evidence.

## Test/build signals
Configure should either enable futex silently, warn about possible kernel support, or error for explicit unsupported `--enable-linux-futex`. Later builds should compile futex code only when the action is expanded.
