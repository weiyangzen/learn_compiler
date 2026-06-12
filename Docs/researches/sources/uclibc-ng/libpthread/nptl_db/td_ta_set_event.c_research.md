# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_set_event.c

## Purpose

`td_ta_set_event.c` enables process-wide NPTL event bits in the inferior.

## Important APIs/Data Structures

The exported API is `td_ta_set_event(const td_thragent_t *, td_thr_events_t *)`. It updates `__nptl_threads_events.event_bits`.

## Control Flow

The function validates the agent, copies the existing event mask, ORs each requested word into the local copy, handles too-short target masks by returning `TD_NOEVENT` if needed, and writes the structure back to the inferior.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_set_event` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Concurrent target updates can race with the read-modify-write. Unsupported event bits beyond the target mask are reported only when nonzero.

## Test/Build Signals

Tests should set `TD_CREATE` and `TD_DEATH`, read back the mask through target memory, and verify unsupported bits behave as `TD_NOEVENT`.
