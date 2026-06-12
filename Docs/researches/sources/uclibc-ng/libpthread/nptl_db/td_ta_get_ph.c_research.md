# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_get_ph.c

## Purpose

`td_ta_get_ph.c` returns the process-service handle associated with a thread agent.

## Important APIs/Data Structures

The exported API is `td_ta_get_ph(const td_thragent_t *, struct ps_prochandle **)`. It exposes the `td_thragent_t.ph` pointer.

## Control Flow

The function validates the agent, stores `ta->ph` into `*ph`, and returns `TD_OK`.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_get_ph` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

The returned pointer remains owned by the debugger/process-service layer; callers must not free it. Invalid or deleted agents return `TD_BADTA`.

## Test/Build Signals

A basic test creates an agent and checks that `td_ta_get_ph` returns the original `ps_prochandle` pointer.
