# Research: sources/uclibc-ng/libpthread/nptl_db/td_init.c

## Purpose

`td_init.c` provides the libthread_db initialization entry point.

## Important APIs/Data Structures

The exported API is `td_init(void)`. It also defines the debug flag `__td_debug` used by the `LOG` macro in non-`NDEBUG` builds.

## Control Flow

`td_init` logs its call and returns `TD_OK`; no global discovery or allocation is performed here.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_init` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

The function is intentionally minimal, so callers must not assume it validates a target process. Debug logging writes depend on `__td_debug` being set externally.

## Test/Build Signals

A smoke test is loading libthread_db, calling `td_init`, and confirming `TD_OK`; debug builds can set `__td_debug` to observe log output.
