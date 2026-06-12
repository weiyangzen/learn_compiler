# Research: sources/musl/src/exit/_Exit.c

## Purpose
Provides the `_Exit` exit/termination compatibility entry point or support object.

## Important APIs/Data Structures
The primary C symbols defined here are `_Exit`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 9 source lines, so its build footprint is small within this subset.

## Control Flow
The flow registers callbacks under locks or runs termination stages in order, escalating to raw process exit where required. Notable calls include `__syscall`, `syscall`, `exit`, `_Exit`.

## Dependencies
Direct includes: `stdlib.h`, `syscall.h`. It depends on musl syscall wrappers for kernel interaction.

## Integration Points
Exports or defines `_Exit` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Termination code must remain async/failure robust; locks, signal state, and callback ordering can deadlock or skip cleanup if changed casually.

## Test/Build Signals
Run process-level tests for atexit ordering, quick_exit ordering, abort signal behavior, assert output, and raw _Exit status.
