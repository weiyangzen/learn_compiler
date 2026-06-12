# Research: sources/valgrind/memcheck/tests/supp.c

## Purpose

`supp.c` is a minimal suppression test that creates an uninitialised conditional branch. It exists to verify that Memcheck reports or suppresses a simple "conditional jump depends on uninitialised value" error at `main`.

## Important APIs/Data Structures

- `main()` declares `volatile int x` so the compiler keeps the variable in memory and does not optimize away the uninitialised read.
- The branch `if (x == 0)` is the entire test stimulus.

## Control Flow

Execution enters `main`, declares an uninitialised volatile local integer, compares it to zero, and returns either `0` or `1`. The return value is deliberately nondeterministic because it depends on undefined program data; Memcheck is expected to flag the conditional use.

## Dependencies

The file includes `<stdlib.h>` but does not use any library API directly. Its behavior depends on compiler treatment of volatile locals and Memcheck's stack-definedness tracking.

## Integration Points

This source is used by suppression-oriented Memcheck tests. The report location is simple and stable, making it suitable for matching a suppression pattern against a single stack frame or function.

## Risks

The program uses undefined C behavior by reading an uninitialised automatic variable. The `volatile` qualifier is essential; removing it may allow the compiler to optimize the condition away or make the report unstable. Since both return paths are possible, test definitions should not treat the exact exit code as a semantic result unless the harness normalizes it.

## Test/Build Signals

Build success should be trivial. Runtime under Memcheck should produce one uninitialised conditional diagnostic unless a suppression file intentionally hides it. The process should not crash; it exits as soon as the branch completes.
