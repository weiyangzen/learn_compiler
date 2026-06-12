# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_tsd_iter.c

## Purpose

`td_ta_tsd_iter.c` iterates process-wide pthread key metadata for thread-specific data.

## Important APIs/Data Structures

The exported API is `td_ta_tsd_iter(const td_thragent_t *, td_key_iter_f *, void *)`. It reads the `__pthread_keys` array and `pthread_key_struct` fields `seq` and `destr`.

## Control Flow

After agent validation, the function walks key indexes while descriptors remain applicable, reads each key structure, skips unused keys whose sequence is even, and calls the callback with the key, destructor, and callback data.

## Dependencies

The implementation depends on `thread_dbP.h`, the public `thread_db.h` types, `proc_service.h` callbacks, descriptor data generated from `structs.def`, and `LOG` tracing controlled by `__td_debug`.

## Integration Points

`td_ta_tsd_iter` is part of the exported libthread_db debugger ABI. It is called by debugger thread support code after `td_ta_new` has created a valid thread agent and uses cached descriptors in `td_thragent_t`.

## Risks

Key array size and descriptor availability determine iteration bounds. Races with key creation/destruction can produce transient sequence/destructor combinations.

## Test/Build Signals

Tests should create keys with and without destructors, iterate them from a debugger stop, and verify invalid agents are rejected.
