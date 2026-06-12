# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_thr_iter.c

## Purpose

`td_ta_thr_iter.c` iterates all known threads in an inferior process.

## Important APIs/Data Structures

The exported API is `td_ta_thr_iter`. The internal helper `iterate_thread_list` walks `list_t` chains rooted at `__stack_user` and `stack_used`, using `pthread.list`, `schedpolicy`, and `schedparam.sched_priority` descriptors.

## Control Flow

The function validates the agent, iterates the user-stack thread list first, then the implementation-allocated stack list. Each list walk copies each `pthread` descriptor once, filters by state and minimum priority, constructs a `td_thrhandle_t`, and invokes the callback. If the user-stack list is uninitialized, it can synthesize the initial thread handle.

## Dependencies

It depends on `thread_dbP.h`, target list descriptors from `structs.def`, `ps_pdread`, and scheduler constants such as `SCHED_OTHER`.

## Integration Points

Debugger thread-list refresh uses this API to enumerate pthreads and then call `td_thr_get_info` or register APIs for each handle.

## Risks

Risks include corrupted target lists, incomplete state filtering, early-startup fake handles, and callback errors being reported as `TD_DBERR`. The code assumes list offsets accurately map from `list_t` node back to `struct pthread`.

## Test/Build Signals

Tests should enumerate zero/one/many threads, user-provided and library-allocated stacks, priority filters, and early startup before `__pthread_initialize_minimal` completes.
