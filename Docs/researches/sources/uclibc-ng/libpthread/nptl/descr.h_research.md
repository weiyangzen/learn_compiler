# Research: sources/uclibc-ng/libpthread/nptl/descr.h

## Purpose
Defines the core private NPTL thread descriptor and related structures for cancellation, cleanup, robust mutexes, TSD, stack metadata, events, scheduling, and resolver state.

## Important APIs/Data Structures
Important definitions include `struct pthread`, `struct pthread_unwind_buf`, `struct xid_command`, `struct robust_list_head`, `struct priority_protection_data`, `PTHREAD_KEY_*`, robust mutex enqueue/dequeue macros, cancellation bit masks, and `IS_DETACHED`.

## Control Flow
No executable body is present. The layout is read and written by thread creation, TLS accessors, cancellation, cleanup, robust mutexes, joins, debugger events, and resolver code.

## Dependencies
Depends on TLS headers, low-level locks, list primitives, resolver definitions, thread-db event types, pthread definitions, and kernel feature macros.

## Integration Points
Private ABI shared by almost every NPTL implementation file and by architecture/TLS assumptions.

## Risks
Layout or bit changes can break cancellation, robust-futex kernel ABI, TLS offsets, debugger event reporting, and assembly/generated constants.

## Test/Build Signals
Compile the full NPTL backend; test lifecycle, cancellation, TSD, robust mutex recovery, debugger events, and resolver isolation.
