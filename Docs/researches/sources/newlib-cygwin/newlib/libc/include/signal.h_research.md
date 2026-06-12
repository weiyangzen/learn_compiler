# Research: sources/newlib-cygwin/newlib/libc/include/signal.h

## Purpose
This public signal header delegates most signal definitions to system headers and exposes compatibility entry points for Newlib users.

## Important APIs/data structures
The important API surface comes from included signal system headers: signal numbers, `sigset_t`, `struct sigaction`, signal handlers, and signal-mask functions. This header also participates in C linkage for signal declarations.

## Control flow
It is a wrapper-style header with include guards and delegated includes. Feature-test visibility in the included system headers controls the final signal API surface.

## Dependencies
It depends on Newlib/system signal headers such as `<sys/signal.h>` and related type definitions, including `sys/_sigset.h`.

## Integration points
`machine/setjmp.h` includes `<signal.h>` for POSIX `sigjmp_buf` support. Threaded builds may route signal-mask handling through pthread APIs.

## Risks
Signal APIs are strongly target- and OS-dependent. If the delegated system headers do not align with machine `setjmp` expectations, signal mask save/restore behavior can break.

## Test/build signals
Compile tests should cover signal handler installation, `sigset_t` operations, and signal-mask APIs. Runtime tests should validate signal delivery and `sigsetjmp`/`siglongjmp` mask restoration where supported.
