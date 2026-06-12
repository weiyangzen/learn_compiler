# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/create_posix_thread.h

## Purpose

`create_posix_thread.h` declares internal Cygwin helpers for creating Windows threads that behave as POSIX/Cygwin threads.

## Important APIs/Data Structures

- `create_new_main_thread_stack(PVOID &allocationbase)` allocates or prepares stack state for a new main thread.
- `pthread_wrapper(PVOID arg)` is the Windows thread start wrapper for pthread execution.
- `create_posix_thread()` creates a thread with explicit start routine, argument, stack address, stack size, guard size, creation flags, and output thread ID.

## Control Flow

The header declares the creation pipeline but does not implement it. The API shape shows that thread creation can wrap the user routine, manage custom stacks and guard pages, and return a Windows `HANDLE` plus thread ID.

## Dependencies

The declarations require Windows types such as `PVOID`, `DWORD`, `HANDLE`, `LPTHREAD_START_ROUTINE`, `ULONG`, and `LPDWORD`. The functions use C linkage.

## Integration Points

Pthread creation, fork stack handling, and Cygwin thread startup code use these helpers to bridge POSIX thread semantics to Windows native threads.

## Risks

Correct stack allocation and guard-size handling are critical for POSIX compatibility and fork safety. The wrapper must initialize Cygwin per-thread state before invoking user code. Calling code must handle returned handles and creation flags without leaking or inheriting unintended handles.

## Test/Build Signals

Build signals include pthread and fork code resolving these declarations. Runtime tests should cover thread creation with default and custom stacks, guard-size behavior, suspended creation flags if supported, correct thread IDs, and Cygwin TLS initialization inside new threads.
