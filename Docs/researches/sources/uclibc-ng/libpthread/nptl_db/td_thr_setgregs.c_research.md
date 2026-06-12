# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_setgregs.c

## Purpose

`td_thr_setgregs.c` writes a thread's general register set through process-service callbacks.

## Important APIs/Data Structures

The exported API is `td_thr_setgregs` with a `prgregset_t` source. It reads `pthread.cancelhandling` and `pthread.tid` for normal handles.

## Control Flow

The fake early initial thread writes registers for `ps_getpid(ph)`. Normal live threads resolve their LWP ID from `pthread.tid` and call `ps_lsetregs`; terminated threads are treated as a no-op success.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_setgregs` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Writing registers is inherently target-sensitive. Stale handles, dead threads, or process-service write failures can make the debugger believe a change was applied when it was skipped for a terminated thread or rejected by the backend.

## Test/Build Signals

Tests should set registers through a controllable inferior and verify terminated-thread writes do not call into the backend.
