# Research: sources/uclibc-ng/libc/stdlib/__exit_handler.c

## Purpose

`sources/uclibc-ng/libc/stdlib/__exit_handler.c implements or selects process-exit handler registration and finalization support`, `including atexit`, `on_exit`, `__cxa_atexit`, `__cxa_finalize`, `__exit_handler`, `and exit` fragments.

## Important APIs/Data Structures

Visible functions are `none`; compile-time selectors are `L___exit_handler`; aliases/visibility entries are `none`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data structures are the exit-function list, handler flavor tags, DSO handles, atomic counters, fork locks, and the shared `_atexit.c` storage used by the selected `L_*` fragments.

## Control Flow

Macro-selected files include `_atexit.c` with one `L_*` selector, while `_atexit.c` contains the shared machinery. Registration adds handlers to the list; finalization walks matching handlers in reverse order, marks entries, invokes callbacks, handles races/fork state, and `exit` runs handlers before final process termination.

## Dependencies

Depends on libc stdlib/unistd/stdio/errno headers, atomic operations, fork locks, uClibc mutexes, and ABI conventions for C++ DSO finalization.

## Integration Points

Integrates with C and C++ runtime startup/shutdown, shared-library unload paths, `atexit`, `on_exit`, `exit`, and libc-hidden finalizer calls.

## Risks

Risks include handler ordering, reentrant registration during exit, DSO-handle matching, fork/thread races, and ensuring callbacks are invoked exactly once.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
