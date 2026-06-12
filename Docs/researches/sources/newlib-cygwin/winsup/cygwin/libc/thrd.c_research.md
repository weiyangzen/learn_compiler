# Research: sources/newlib-cygwin/winsup/cygwin/libc/thrd.c

## Purpose

`thrd.c` implements C11 thread lifecycle and utility APIs on top of pthreads for Cygwin.

## Important APIs/Data Structures

Public APIs are `thrd_create`, `thrd_current`, `thrd_detach`, `thrd_equal`, `thrd_exit`, `thrd_join`, `thrd_sleep`, and `thrd_yield`. The private `struct thrd_param` carries the user start function and argument, and `thrd_entry` adapts an `int` C11 return value to a `void *` pthread return.

## Control Flow

`thrd_create` allocates a parameter object, stores the user function and argument, and starts a pthread using `thrd_entry`; the entry wrapper frees the parameter and returns the integer result through an integer-pointer cast. Join and detach delegate to pthread APIs, `thrd_exit` calls `pthread_exit`, `thrd_sleep` loops around `nanosleep` for interrupt handling, and `thrd_yield` calls `sched_yield`.

## Dependencies

Dependencies are `<pthread.h>`, `<stdint.h>`, `<stdlib.h>`, `<errno.h>`, `nanosleep`, `sched_yield`, and local `threads.h` definitions.

## Integration Points

This file is the thread part of Cygwin's C11 threads facade, paired with the mutex and thread-specific storage files in this work item.

## Risks

Risks include casting integer thread results through `intptr_t`, allocation failure before thread creation, preserving `remaining` on interrupted sleep, and translating pthread errors into coarse C11 status constants.

## Test/Build Signals

Build signals are successful pthread-backed C11 thread symbols. Tests should cover create/join result propagation, detach, equality, current thread identity, explicit `thrd_exit`, interrupted and invalid sleeps, and yield availability.
