# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_event_enable.c

## Purpose

`td_thr_event_enable.c` toggles event reporting for one target thread and the early initial-thread fallback variable.

## Important APIs/Data Structures

The exported API is `td_thr_event_enable(const td_thrhandle_t *, int)`. It writes `pthread.report_events` and `__nptl_initial_report_events`.

## Control Flow

If `th_unique` is nonzero, the function writes the boolean state into the thread descriptor. It then always writes `__nptl_initial_report_events` to cover the startup window before the initial descriptor has copied the value.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_event_enable` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

The broad write to `__nptl_initial_report_events` is intentional but can look surprising for non-initial threads. Descriptor lookup failures propagate from either write.

## Test/Build Signals

Tests should toggle event reporting before and after pthread initialization and confirm create/death events respect the setting.
