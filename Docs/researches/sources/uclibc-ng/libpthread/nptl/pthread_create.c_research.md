# Research: sources/uclibc-ng/libpthread/nptl/pthread_create.c

## Purpose
Implements thread creation and thread-start/exit housekeeping for uClibc-ng NPTL. It also includes stack allocation and low-level clone creation code and owns thread-count/debugger state.

## Important APIs/Data Structures
Exports `pthread_create`; defines `__find_in_stack_list`, `__nptl_deallocate_tsd`, `__free_tcb`, `start_thread`, `__pthread_debug`, `__nptl_nthreads`, debugger event state, and static-link symbol requirements. It consumes `struct pthread_attr`, `struct pthread`, TSD key tables, robust-list data, and stack-cache lists.

## Control Flow
`pthread_create` selects default attributes, allocates a stack/TCB, initializes TLS self-pointers, start routine, flags, join state, scheduling data, guards, and optional explicit scheduling before calling `create_thread`. The new thread enters `start_thread`, installs resolver/robust-list state, fixes cancellation masks, registers a cleanup jump buffer, synchronizes stopped starts, calls the user start routine, runs TSD destructors, decrements the global thread count, reports debugger death events, handles robust mutex owner-death fallback, releases unused stack pages, frees detached TCBs, and exits via the clone thread-exit path.

## Dependencies
Depends on `pthreadP.h`, `allocatestack.c`, `createthread.c`, atomics, low-level futex locks, resolver state, dynamic-loader/debugger metadata, and kernel robust-list support.

## Integration Points
This is the lifecycle hub for all pthread objects. Join/detach observe `pd->tid`, `pd->joinid`, and `pd->result`; cancellation unwinds through the cleanup buffer installed here; mutex robust lists depend on per-thread robust state; TSD cleanup uses the key table shared with key APIs.

## Risks
Races around TCB lifetime, detached-vs-joinable cleanup, robust mutex lists, debugger event reporting, and setxid waits are high risk. Stack allocation and scheduling validation must preserve ABI and kernel clone expectations.

## Test/Build Signals
Build signals include successful inclusion of stack/create helper C files and static-link requirements. Runtime tests should cover basic create/join, detached creation, inherited and explicit scheduling, TSD destructor iteration, cancellation during start, robust mutex owner death, and last-thread process exit.
