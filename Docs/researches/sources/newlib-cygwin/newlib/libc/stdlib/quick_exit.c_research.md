# Research: sources/newlib-cygwin/newlib/libc/stdlib/quick_exit.c

## Purpose
Implements C11 `at_quick_exit` registration and `quick_exit` termination with a simpler handler stack than normal `atexit`.

## Important APIs/Data Structures
Exports `at_quick_exit(void (*)(void))` and `quick_exit(int)`. Uses `struct quick_exit_handler { next, cleanup }` as a singly linked LIFO stack protected by `__at_quick_exit_mutex` unless `__SINGLE_THREAD__`.

## Control Flow
Registration allocates a node, fills it, locks, pushes it on `handlers`, unlocks, and returns `0` or `1` on allocation failure. `quick_exit` walks the stack in current order, calls each cleanup, then calls `_exit(status)`.

## Dependencies
Uses `<stdlib.h>`, `<unistd.h>`, `<sys/lock.h>`, `malloc`, and `_exit`.

## Integration Points
Separate from `atexit` and C++ DSO destructor handling. It bypasses stdio flushing and normal exit cleanup by ending with `_exit`.

## Risks
Handlers are not freed, and `quick_exit` does not lock while walking. Recursive registration or concurrent quick-exit behavior can be subtle.

## Test/Build Signals
Tests should check LIFO order, allocation failure return, and direct termination status. Threaded builds should verify registration locking compiles with `__LOCK_INIT`.
