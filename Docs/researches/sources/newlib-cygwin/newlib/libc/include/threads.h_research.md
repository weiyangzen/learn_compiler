# Research: sources/newlib-cygwin/newlib/libc/include/threads.h

## Purpose
This header declares the C11 threads API for Newlib. It provides common enum values, callback typedefs, `thread_local` mapping, and function prototypes while relying on `machine/_threads.h` for concrete thread, mutex, condition, and once types.

## Important APIs/Data Structures
Typedefs include `tss_dtor_t` and `thrd_start_t`. Enums define mutex flags `mtx_plain`, `mtx_recursive`, `mtx_timed` and return codes `thrd_busy`, `thrd_error`, `thrd_nomem`, `thrd_success`, `thrd_timedout`. Prototypes cover `call_once`, condition variables, mutex lifecycle/locking, thread create/current/detach/equal/exit/join/sleep/yield, and thread-specific storage create/delete/get/set.

## Control Flow
There is no implementation logic here. Compile-time control maps `thread_local` to `_Thread_local` for C and pre-C++11 modes. Function declarations use thread-safety annotations from `sys/cdefs.h` through the included machine thread definitions.

## Dependencies
It includes `machine/_threads.h` for `once_flag`, `cnd_t`, `mtx_t`, `thrd_t`, and `tss_t`, and `time.h` for `struct timespec`. It relies on `__BEGIN_DECLS`, `_Noreturn`, and lock annotation macros being available from the include chain.

## Integration Points
C11 application code and libc thread implementations use this as the public API contract. The machine header supplies target-specific type representations and likely bridges to pthreads or another threading backend.

## Risks
Enum values and type definitions must match the implementation. If the target machine header lacks required C11 thread types, this header will not compile. Timed lock/wait/sleep functions depend on consistent `timespec` semantics.

## Test/Build Signals
Compile tests should include `<threads.h>` in C11, older C with compiler extensions, and C++ modes. Runtime tests should cover thread creation/join, detach, mutex variants, timed waits, condition broadcast/signal, call-once, thread-specific storage destructors, and return-code mapping.
