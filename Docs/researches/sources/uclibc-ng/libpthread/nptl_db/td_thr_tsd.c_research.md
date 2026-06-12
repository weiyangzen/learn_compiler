# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_tsd.c

## Purpose

`td_thr_tsd.c` reads a thread-specific data value for a given pthread key.

## Important APIs/Data Structures

The exported API is `td_thr_tsd(const td_thrhandle_t *, thread_key_t, void **)`. It reads `__pthread_keys`, `pthread.specific`, `pthread_key_data_level2.data`, `pthread_key_data.seq`, and `pthread_key_data.data`.

## Control Flow

The function validates that the key is allocated by checking the global key sequence, computes first- and second-level indexes from the target second-level array size, reads the thread's first-level pointer, copies the second-level key-data record, checks sequence equality, and returns the stored value.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_thr_tsd` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

TSD lookup is sensitive to key sequence races and two-level array sizing. Missing per-thread second-level storage returns `TD_NOTSD`, while invalid global keys return `TD_BADKEY`.

## Test/Build Signals

Tests should inspect set and unset TSD values, destroyed/reused keys, and keys beyond the supported descriptor range.
