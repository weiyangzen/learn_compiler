# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_event_getmsg.c

## Purpose

`td_ta_event_getmsg.c` retrieves the next pending process-wide thread event from the inferior.

## Important APIs/Data Structures

The exported API is `td_ta_event_getmsg(const td_thragent_t *, td_event_msg_t *)`. It reads `__nptl_last_event`, `pthread.eventbuf`, `td_eventbuf_t.eventnum`, `td_eventbuf_t.eventdata`, and `pthread.nextevent`.

## Control Flow

The function validates the agent, reads the last-event thread pointer, returns `TD_NOMSG` if zero, copies that thread's event buffer, builds a static `td_thrhandle_t`, fills the message, clears the target event buffer, advances `__nptl_last_event`, and clears the current descriptor's `nextevent` when needed.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_event_getmsg` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

It uses a static thread handle, so concurrent callers can overwrite `msg->th_p`. Corrupt event lists or zero `eventnum` on a listed thread return `TD_DBERR`.

## Test/Build Signals

Tests should enable create/death events, trigger them, call `td_ta_event_getmsg`, and confirm the message data is returned once and then cleared.
