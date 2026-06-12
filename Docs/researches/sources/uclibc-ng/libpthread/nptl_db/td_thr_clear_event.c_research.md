# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_clear_event.c

## Purpose

`td_thr_clear_event.c` clears per-thread event mask bits in a target pthread descriptor.

## Important APIs/Data Structures

The exported API is `td_thr_clear_event(const td_thrhandle_t *, td_thr_events_t *)`. It reads and writes `pthread.eventbuf.eventmask.event_bits`.

## Control Flow

The function copies the thread's current event mask, clears requested bits word by word, handles short target masks with `TD_NOEVENT`, and writes the updated words back.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_clear_event` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Invalid or stale thread handles can target wrong memory because the function relies on `th_unique`. Event updates can race with the inferior.

## Test/Build Signals

Tests should enable a per-thread event, clear it, and confirm the thread descriptor mask changes without affecting process-wide masks.
