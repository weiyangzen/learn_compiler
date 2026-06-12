# Research: sources/valgrind/helgrind/tests/hg06_readshared.c

## Purpose
This positive test verifies that concurrent read-only sharing of initialized data is allowed.

## Important APIs/Data Structures
Static `int shared` is initialized by `main()` and read by `t1()` and `t2()`. Worker return values encode reads but do not mutate shared memory.

## Control Flow
`main()` writes `shared = 22`, creates two readers, joins them, asserts the value remains unchanged, and exits.

## Dependencies
It depends on pthreads and assertions.

## Integration Points
This is a baseline for Helgrind's read-shared state, ensuring it does not report races for concurrent reads after parent initialization.

## Risks
Adding any write in a worker would change the expected access-state classification.

## Test/Build Signals
Expected Helgrind output is clean, and the assertion `shared == 22` passes.
