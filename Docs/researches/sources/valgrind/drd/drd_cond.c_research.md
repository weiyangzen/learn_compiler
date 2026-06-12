# Research: sources/valgrind/drd/drd_cond.c

## Purpose
`drd_cond.c` models pthread condition variable state. It tracks initialization, destruction, waiter counts, the mutex associated with current waiters, and suspicious signaling without the associated mutex.

## Important APIs/Data Structures
Public functions include `DRD_(cond_set_report_signal_unlocked)`, `DRD_(cond_set_trace)`, `DRD_(cond_get)`, `DRD_(cond_pre_init)`, `DRD_(cond_post_destroy)`, `DRD_(cond_pre_wait)`, `DRD_(cond_post_wait)`, `DRD_(cond_pre_signal)`, and `DRD_(cond_pre_broadcast)`. The main data structure is `struct cond_info` from `drd_clientobj.h`, with `waiter_count` and `mutex` fields.

## Control Flow
`cond_pre_init()` reports double initialization and allocates a `ClientCondvar`. `cond_pre_wait()` creates or retrieves the condition object, verifies consistent mutex association, checks for recursive mutex misuse, and increments `waiter_count`; the dispatcher has already modeled the mutex unlock. `cond_post_wait()` decrements the waiter count and clears the associated mutex when no waiters remain. Signal and broadcast validate lazy initialization by comparing memory with `PTHREAD_COND_INITIALIZER`, allocate if needed, and optionally report signaling while the associated mutex is not held.

## Dependencies
The file depends on the client object registry, mutex state queries, error reporting, Valgrind error manager, memory comparison, and current thread/IP helpers. It reads `DRD_(pthread_cond_initializer)` and `DRD_(pthread_cond_initializer_size)` declared in `drd_cond.h`.

## Integration Points
`drd_clientreq.c` calls condition pre/post functions around intercepted pthread condition operations. `drd_error.c` formats `CondErr`, `CondDestrErr`, `CondRaceErr`, and `CondWaitErr`. `drd_main.c` configures unlocked-signal reporting and trace output through command-line options.

## Risks
Condition variables initialized statically are detected by byte comparison against `PTHREAD_COND_INITIALIZER`; platform representation changes matter. Destroying while waiters exist and waiting with inconsistent mutexes are explicit diagnostics. The unlocked signal report is heuristic: POSIX allows lost signals, so this warning can indicate but does not prove a race.

## Test/Build Signals
Tests should cover explicit init/destroy, static initializer use, wait with consistent and inconsistent mutexes, destroy during wait, and `--report-signal-unlocked`. `--trace-cond=yes` provides runtime tracing for init, wait, signal, broadcast, and destroy paths.
