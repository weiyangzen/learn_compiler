# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_event_addr.c

## Purpose

`td_ta_event_addr.c` returns breakpoint addresses for supported process-wide thread events.

## Important APIs/Data Structures

The exported API is `td_ta_event_addr(const td_thragent_t *, td_event_e, td_notify_t *)`. It supports `TD_CREATE` and `TD_DEATH` by looking up `__nptl_create_event` and `__nptl_death_event`.

## Control Flow

After agent validation, the function switches on the event, looks up the target symbol, and fills `addr->type = NOTIFY_BPT` plus `addr->u.bptaddr` on success. Unsupported events return `TD_NOEVENT`.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_event_addr` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Only create and death events are supported. Missing event symbols, wrong symbol names, or an invalid `LIBPTHREAD_SO` mapping make the debugger unable to plant breakpoints.

## Test/Build Signals

Tests should ask for `TD_CREATE`, `TD_DEATH`, and an unsupported event, then verify breakpoint addresses resolve only for the supported pair.
