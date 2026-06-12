# Research: sources/uclibc-ng/libpthread/nptl/libc-cancellation.c

## Purpose
Builds libc-facing asynchronous cancellation helpers by mapping pthread cancellation helper names to libc symbol names before including the shared `cancellation.c` implementation.

## Important APIs/Data Structures
Defines `__libc_enable_asynccancel` and `__libc_disable_asynccancel` through macro remapping of `__pthread_enable_asynccancel` and `__pthread_disable_asynccancel`.

## Control Flow
The file has compile-time control flow only: it includes `pthreadP.h`, remaps helper names with preprocessor defines, then includes `cancellation.c` so the same implementation body is emitted for libc cancellation points.

## Dependencies
Depends on `pthreadP.h` and the adjacent included `cancellation.c` implementation. Runtime behavior depends on `struct pthread.cancelhandling` bit semantics declared in private headers.

## Integration Points
Used by libc cancellation points through `LIBC_CANCEL_ASYNC` and `LIBC_CANCEL_RESET` macros in `pthreadP.h`, allowing libc syscalls to temporarily switch to asynchronous cancellation mode.

## Risks
Name remapping must match symbol visibility expectations for libc. Divergence from libpthread cancellation helpers would break cancellation-point behavior.

## Test/Build Signals
Build signals are correct symbol emission for libc cancellation helpers. Runtime signals are cancellation-point tests for blocking libc calls that should respond to pthread cancellation.
