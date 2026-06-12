# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_clear_event.c

## Purpose

`td_ta_clear_event.c` clears process-wide NPTL event enable bits in the inferior.

## Important APIs/Data Structures

The exported API is `td_ta_clear_event(const td_thragent_t *, td_thr_events_t *)`. It reads `__nptl_threads_events` and updates `td_thr_events_t.event_bits` words.

## Control Flow

After `ta_ok`, the function locates the event mask, copies it from the inferior, loops over `TD_EVENTSIZE`, clears requested bits, writes the local copy, and stores the structure back. If the target mask has fewer words, nonzero requested bits beyond the target return `TD_NOEVENT`.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_clear_event` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Risks are target structure-size mismatch, partial event masks, and racing with the inferior changing event masks concurrently.

## Test/Build Signals

Tests should set and clear create/death events under a debugger and verify `__nptl_threads_events` changes in the inferior.
