# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_delete.c

## Purpose

`td_ta_delete.c` detaches and frees a libthread_db thread-agent handle.

## Important APIs/Data Structures

The exported API is `td_ta_delete(td_thragent_t *)`. It manipulates the `list_t` node embedded in `td_thragent_t` and frees memory allocated by `td_ta_new`.

## Control Flow

The function validates the agent with `ta_ok`, removes it from `__td_agent_list`, frees it, and returns `TD_OK`.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_delete` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Using a stale agent after deletion is unsafe. Passing a pointer not on `__td_agent_list`, including `NULL`, returns `TD_BADTA`.

## Test/Build Signals

Tests should create and delete an agent, then confirm a second delete or use of the old pointer returns `TD_BADTA` where checked.
