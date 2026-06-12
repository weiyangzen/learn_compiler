# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_event_getmsg.c

## Purpose

`td_thr_event_getmsg.c` retrieves and clears the pending event message from a specific thread descriptor.

## Important APIs/Data Structures

The exported API is `td_thr_event_getmsg(const td_thrhandle_t *, td_event_msg_t *)`. It reads `pthread.eventbuf`, `td_eventbuf_t.eventnum`, and `td_eventbuf_t.eventdata`.

## Control Flow

The function copies the thread event buffer, returns `TD_NOMSG` if `eventnum` is `TD_EVENT_NONE`, fills the caller's `td_event_msg_t` with the event, thread handle, and data, zeroes the local buffer, and writes it back to the inferior.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_event_getmsg` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

A stale `th_unique` or corrupted event buffer can yield wrong event data. The function clears the event after reading, so repeated reads are destructive.

## Test/Build Signals

Tests should trigger a thread-local event, read it once successfully, and confirm a second read reports no message.
