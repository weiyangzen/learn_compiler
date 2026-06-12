# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_get_info.c

## Purpose

`td_thr_get_info.c` fills a `td_thrinfo_t` snapshot for a target thread.

## Important APIs/Data Structures

The exported API is `td_thr_get_info(const td_thrhandle_t *, td_thrinfo_t *)`. It reads `pthread.specific`, `schedpolicy`, `schedparam.sched_priority`, `tid`, `cancelhandling`, `report_events`, `start_routine`, and event-mask words.

## Control Flow

For the fake early initial thread, it uses default zero values and reads `__nptl_initial_report_events`. For normal threads, it copies the whole `pthread` descriptor, reads fields locally, clears the output structure, sets IDs, TLS pointer, priority, type, state, LWP ID, trace flag, start function, and event mask.

## Dependencies

It depends on `thread_dbP.h`, cancellation bit masks from `pthreadP.h`, `ps_getpid`, and descriptors from `structs.def`.

## Integration Points

Debuggers use this as the main conversion from an opaque thread handle to displayable state and LWP identity.

## Risks

The state mapping is intentionally coarse and depends on `EXITING_BITMASK` and `TERMINATED_BITMASK`. Early fake handles lack most descriptor data. Races with thread exit can change `tid` or cancellation bits while reading.

## Test/Build Signals

Tests should query running, exiting, terminated, and early-main-thread handles and compare LWP IDs, priorities, trace flags, and event masks.
