# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_getfpregs.c

## Purpose

`td_thr_getfpregs.c` reads a thread's floating-point register set through process-service callbacks.

## Important APIs/Data Structures

The exported API is `td_thr_getfpregs` with a `prfpregset_t` destination. It reads `pthread.cancelhandling` and `pthread.tid` for normal thread handles.

## Control Flow

For the fake early initial thread it reads registers from `ps_getpid(ph)`. For normal threads, it checks `TERMINATED_BITMASK`; terminated threads return a zeroed register set, while live threads read the LWP's registers with `ps_lgetfpregs`.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_getfpregs` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Register availability and exact layout are target-dependent. A race with thread termination can produce zeros instead of live registers, and process-service failures collapse to `TD_ERR`.

## Test/Build Signals

Tests should read registers for the initial thread, a worker thread, and a terminated thread; process-service failures should be reported as `TD_ERR`.
