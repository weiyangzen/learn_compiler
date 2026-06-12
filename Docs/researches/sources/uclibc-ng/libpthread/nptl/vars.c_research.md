# Research: sources/uclibc-ng/libpthread/nptl/vars.c

## Purpose

`vars.c` defines shared NPTL global state used by thread creation, TLS bookkeeping, SMP detection, and pthread-specific data.

## Important APIs/Data Structures

Important objects are `__default_stacksize`, `__is_smp`, optional `__pthread_multiple_threads`, and `__pthread_keys[PTHREAD_KEYS_MAX]` with hidden data export.

## Control Flow

There is no function-level control flow. The file provides storage definitions; initialization differs for shared and non-shared builds, with static builds defaulting `__default_stacksize` to `PTHREAD_STACK_MIN`.

## Dependencies

It depends on `pthreadP.h`, `tls.h`, `stdlib.h`, and `unistd.h` for pthread constants and TLS feature conditionals.

## Integration Points

The globals are consumed by pthread initialization, thread creation, once/key APIs, and libthread_db descriptor generation for `__pthread_keys`.

## Risks

Storage-class changes can create duplicate definitions or hidden-symbol mismatches. Incorrect defaults affect stack sizing, multi-thread detection, and thread-specific data lookup.

## Test/Build Signals

Build signals are successful libpthread linkage without common-symbol conflicts. Runtime signals include pthread key create/get/set/destructor tests and stack-size default tests.
