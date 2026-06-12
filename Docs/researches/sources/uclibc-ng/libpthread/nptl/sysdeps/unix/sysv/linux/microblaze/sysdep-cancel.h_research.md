# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/microblaze/sysdep-cancel.h

## Purpose
- Cancellation and single-thread fast-path definitions for microblaze Linux sysdeps.

## Important APIs/Data Structures
- Defines `SINGLE_THREAD_P`, sometimes `RTLD_SINGLE_THREAD_P`, `NO_CANCELLATION`, and architecture-local aliases such as `__local_multiple_threads`.

## Control Flow
- At compile time the header selects whether wrappers can bypass cancellation machinery when the process is single-threaded; at runtime the macros inspect TLS or global multiple-thread flags.

## Dependencies
- Includes architecture syscall/TLS support such as `sysdep.h`, `tls.h`, and pthread private headers.

## Integration Points
- Consumed by cancellable syscall wrappers and dynamic-loader/libpthread code paths that need a low-overhead single-thread check.

## Risks
- Incorrect TLS member access or wrong `__local_multiple_threads` alias can make cancellation points behave incorrectly or add unsafe cancellation in single-thread contexts.

## Test/Build Signals
- Build signals are successful compilation in libc, libpthread, librt, and rtld modes; runtime signals are cancellation tests for blocking syscalls and single-thread fast-path coverage.
