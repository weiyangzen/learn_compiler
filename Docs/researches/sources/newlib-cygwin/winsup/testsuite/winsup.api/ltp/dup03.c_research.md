# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/dup03.c

## Purpose

This negative `dup(2)` test fills the process file descriptor table and then verifies that `dup(Fd[0])` fails with `EMFILE`.

## Important APIs/Data Structures

`Fd` is a dynamically allocated array sized from `sysconf(_SC_OPEN_MAX)`, `Nfds` tracks open descriptors, and `Fname` is the temp file repeatedly opened. The test uses `open`, `dup`, `close`, `malloc`, `free`, and LTP macros.

## Control Flow

`setup` queries the descriptor limit, allocates the descriptor array, enters a temp directory, and opens the same file until `open` fails with `EMFILE` or the limit is reached. The main loop calls `dup(Fd[0])` and expects `EMFILE`. Cleanup closes all tracked descriptors.

## Dependencies

It depends on `_SC_OPEN_MAX`, descriptor limits, regular-file opens, and enough resources to fill the table.

## Integration Points

This stresses Cygwin descriptor allocation failure behavior and ensures `dup` reports table exhaustion consistently.

## Risks

Filling the descriptor table is resource-intensive and can be slow or disruptive under constrained harnesses. The setup loop writes `Fd[Nfds-1]` while iterating up to `maxfds`, which relies on allocation exactly matching the queried limit. Other inherited descriptors reduce available slots.

## Test/Build Signals

Passing output is `dup` failure with `EMFILE` after setup has exhausted descriptors. Unexpected success means descriptor accounting or limit enforcement changed.
