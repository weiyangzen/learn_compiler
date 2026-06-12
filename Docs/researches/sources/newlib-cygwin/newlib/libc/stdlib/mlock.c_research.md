# Research: sources/newlib-cygwin/newlib/libc/stdlib/mlock.c

## Purpose

`mlock.c` provides default malloc lock hooks for configurations that need allocator locking symbols.

## Important APIs/Data Structures

- `__malloc_lock(struct _reent *ptr)` is called before allocator critical sections.
- `__malloc_unlock(struct _reent *ptr)` is called after allocator critical sections.

## Control Flow

The functions wrap the global malloc lock primitive from `sys/lock.h`, unless platform configuration supplies different locking behavior.

## Dependencies

`malloc.h` declares allocator hooks and `sys/lock.h` supplies lock objects/functions.

## Integration Points

The shared malloc implementation calls these hooks around heap metadata mutations. Ports can override or configure them to integrate with an RTOS or threading system.

## Risks

- A no-op or incorrectly initialized lock makes malloc unsafe under concurrent use.
- Recursive allocator calls from inside lock acquisition or release can deadlock depending on the platform lock type.

## Test/Build Signals

Build should provide exactly one lock/unlock pair for the allocator. Runtime stress should run concurrent malloc/free/realloc and check for heap corruption or deadlock.
