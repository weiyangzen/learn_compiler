# Research: sources/uclibc-ng/libpthread/nptl/pthread_cond_init.c

## Purpose
Initializes condition variable internal state from optional condition attributes, including process-sharing marker and clock id storage.

## Important APIs/Data Structures
Exports `__pthread_cond_init` and weak-aliases `pthread_cond_init`. It writes internal lock, futex, waiter count/clock field, sequence counters, mutex association marker, and broadcast sequence.

## Control Flow
The function sets the internal lock and futex to initial values, encodes the selected clock in `__nwaiters`, zeros sequence counters, sets `__mutex` to `NULL` for private or `~0l` for process-shared attribute marker, and initializes broadcast sequence to zero.

## Dependencies
Depends on `pthreadP.h`, `struct pthread_condattr.value` bit layout, and condvar waiter-count constants.

## Integration Points
Provides the state used by condvar wait/signal/broadcast/destroy code and by condattr get/set APIs.

## Risks
The overloaded `__nwaiters` and `__mutex` fields must match wait/destroy expectations. Incorrect process-shared encoding changes futex scope.

## Test/Build Signals
Tests should initialize default and process-shared condvars, set/get clock attributes, and run wait/signal/broadcast smoke tests with the initialized object.
