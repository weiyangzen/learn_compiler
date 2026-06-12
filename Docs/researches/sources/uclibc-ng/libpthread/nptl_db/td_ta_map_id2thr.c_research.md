# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_map_id2thr.c

## Purpose

`td_ta_map_id2thr.c` maps a pthread ID value directly to a libthread_db thread handle.

## Important APIs/Data Structures

The exported API is `td_ta_map_id2thr(const td_thragent_t *, pthread_t, td_thrhandle_t *)`. It fills `td_thrhandle_t.th_ta_p` and `th_unique`.

## Control Flow

After `ta_ok`, the function stores the agent pointer and casts the pthread ID to `psaddr_t` for `th_unique`.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_map_id2thr` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

This assumes the pthread ID ABI is the thread descriptor address. If the target pthread representation changes, this direct mapping becomes invalid.

## Test/Build Signals

Tests should map a known `pthread_t` and then call `td_thr_validate` or `td_thr_get_info` on the resulting handle.
