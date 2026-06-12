# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_set_event.c

## Purpose

`td_thr_set_event.c` sets per-thread event mask bits in a target pthread descriptor.

## Important APIs/Data Structures

The exported API is `td_thr_set_event(const td_thrhandle_t *, td_thr_events_t *)`. It updates `pthread.eventbuf.eventmask.event_bits`.

## Control Flow

The function reads each current event-mask word, ORs in the requested bits, writes the word back, and reports `TD_NOEVENT` if the requested event is outside the target-supported words.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_set_event` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Per-thread event updates can race with target code. The function trusts `th_unique` and descriptor offsets to address the right event buffer.

## Test/Build Signals

Tests should set a per-thread event mask, retrieve it through `td_thr_get_info`, and verify unsupported bits are rejected.
