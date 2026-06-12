# Research: sources/uclibc-ng/libpthread/nptl/unwind.c

## Purpose

`unwind.c` implements pthread cancellation unwinding and cleanup-handler execution for NPTL.

## Important APIs/Data Structures

Important functions are `__pthread_unwind` and `__pthread_unwind_next`. Under `HAVE_FORCED_UNWIND`, helper callbacks `unwind_stop` and `unwind_cleanup` drive `_Unwind_ForcedUnwind`. Key data structures are `pthread_unwind_buf`, `_pthread_cleanup_buffer`, the thread's `exc`, and the thread-local `cleanup` chain.

## Control Flow

With forced unwind support, `__pthread_unwind` installs an exception object in `THREAD_SELF`, calls `_Unwind_ForcedUnwind`, and `unwind_stop` executes cleanup handlers whose frames are being unwound before long-jumping at the target buffer. Without forced unwind, it walks the cleanup chain directly and jumps with `__libc_unwind_longjmp`. `__pthread_unwind_next` resumes the previous unwind buffer.

## Dependencies

Dependencies include `pthreadP.h`, `jmpbuf-unwind.h`, stack-growth macros, libgcc unwind APIs, TLS access macros, and low-level write/abort syscalls for fatal non-rethrow cases.

## Integration Points

The file integrates cancellation points, cleanup push/pop compatibility, C++ exception interoperation, and hidden pthread unwind symbols used across libpthread.

## Risks

Risks include stack-direction mistakes, incorrect frame comparisons for non-main stacks, cleanup handlers running in the wrong order, or C++ code catching and swallowing forced unwind exceptions. The no-forced-unwind fallback is less precise because it jumps directly.

## Test/Build Signals

Signals are cancellation tests with nested cleanup handlers, C++ cancellation tests that rethrow forced unwind, and builds both with and without `HAVE_FORCED_UNWIND`.
