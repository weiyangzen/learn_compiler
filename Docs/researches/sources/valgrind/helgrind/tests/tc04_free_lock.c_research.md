# Research: sources/valgrind/helgrind/tests/tc04_free_lock.c

## Purpose
This negative test checks Helgrind diagnostics when memory containing a locked mutex is freed or when stack mutexes are abandoned while locked.

## Important APIs/Data Structures
`XX` embeds a `pthread_mutex_t lock` inside large padding arrays. Functions `bar()` and `foo()` create stack mutexes and lock them without unlocking.

## Control Flow
`main()` allocates `XX`, initializes and locks its mutex, frees the whole structure, then calls `bar`, `foo`, and `bar` to exercise stack-lifetime variants.

## Dependencies
It depends on pthread mutexes, malloc/free, and assertions.

## Integration Points
The test validates Helgrind's locked-lock-at-deallocation and stack-frame teardown reporting.

## Risks
The program intentionally leaks locked state and frees locked memory. Running outside Helgrind may be undefined or libc-dependent.

## Test/Build Signals
Expected stderr reports freeing or abandoning locked synchronization objects.
