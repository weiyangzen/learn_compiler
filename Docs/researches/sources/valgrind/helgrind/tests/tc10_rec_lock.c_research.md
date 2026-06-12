# Research: sources/valgrind/helgrind/tests/tc10_rec_lock.c

## Purpose
This test exercises recursive mutex tracking, including over-unlocking after the recursive lock count reaches zero.

## Important APIs/Data Structures
`nearly_main()` creates a mutex attribute with `PTHREAD_MUTEX_RECURSIVE`, initializes `mx1`, locks it three times, unlocks three times, then attempts a fourth unlock.

## Control Flow
`main()` calls `nearly_main()`. Diagnostic `fprintf` calls mark each lock/unlock stage.

## Dependencies
It depends on `_GNU_SOURCE`, pthread mutex attributes, assertions, stdio, and stdlib.

## Integration Points
The file validates Helgrind's recursive lock count and invalid unlock reporting.

## Risks
Return behavior for over-unlock may differ by pthread implementation, but the Helgrind diagnostic is the intended signal.

## Test/Build Signals
Expected stderr should show no errors for the balanced recursive operations and an error at unlock #4.
