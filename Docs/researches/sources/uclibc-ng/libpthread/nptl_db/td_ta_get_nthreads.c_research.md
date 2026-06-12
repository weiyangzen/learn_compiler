# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_get_nthreads.c

## Purpose

`td_ta_get_nthreads.c` reports the inferior process's NPTL thread count.

## Important APIs/Data Structures

The exported API is `td_ta_get_nthreads(const td_thragent_t *, int *)`. It reads the target variable `__nptl_nthreads` through `DB_GET_VALUE`.

## Control Flow

After agent validation, the function fetches `__nptl_nthreads`, casts it through `uintptr_t`, stores it in `*np`, and returns the descriptor/read status.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_get_nthreads` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

The count is only as current as the inferior variable and can race with thread creation or exit. Descriptor lookup failure propagates as an error.

## Test/Build Signals

Tests should compare `td_ta_get_nthreads` with known thread creation/join scenarios under a stopped inferior.
