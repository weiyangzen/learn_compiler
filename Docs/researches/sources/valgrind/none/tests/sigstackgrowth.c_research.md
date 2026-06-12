# Research: sources/valgrind/none/tests/sigstackgrowth.c

## Purpose
Checks that Valgrind can build nested signal frames far enough to grow the stack by at least 4 MB during recursive signal delivery.

## Important APIs/Data Structures
Global `deep` stores the target low stack address and `SIZE` is 4 MB. `handler()` compares a local variable's address to `deep`, prints `PASSED` and exits when sufficiently deep, otherwise sends itself SIGUSR1 again.

## Control Flow
`main()` computes `deep`, installs `handler` for SIGUSR1 with `SA_NODEFER` when available, sends SIGUSR1 to itself, and prints `FAILED` only if recursive delivery unexpectedly returns.

## Dependencies
Depends on signal, stdio, stdlib, sys/types, and unistd headers. Requires signal semantics supporting nested delivery with `SA_NODEFER`.

## Integration Points
Generic signal-frame/stack-growth regression for Valgrind's signal delivery machinery.

## Risks
Without `SA_NODEFER`, the test can loop incorrectly or fail to grow the stack; the source guards the flag but behavior on platforms without it may differ. It assumes downward-growing stacks via `&here < deep`.

## Test/Build Signals
Passing output is `PASSED` and exit 0. `FAILED` or abnormal signal termination indicates signal-frame or stack-growth issues.
