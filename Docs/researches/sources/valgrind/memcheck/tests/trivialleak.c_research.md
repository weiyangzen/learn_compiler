# Research: sources/valgrind/memcheck/tests/trivialleak.c

## Purpose

`trivialleak.c` is a minimal leak-generation test. It allocates many one-byte blocks without freeing them so Memcheck leak checking has predictable definitely-lost allocations to report.

## Important APIs/Data Structures

- `test()` loops 1000 times and assigns the result of `malloc(1)` to an unused local pointer.
- `main()` calls `test()` and returns zero.
- The `leak` variable is marked `__attribute__((unused))` to suppress compiler warnings while keeping the allocation statement explicit.

## Control Flow

Execution enters `main`, calls `test`, performs 1000 one-byte heap allocations, drops all pointers as the loop advances and when `test()` returns, then exits normally. No free is performed.

## Dependencies

The source depends only on `<stdlib.h>` and the allocator. Meaningful behavior depends on Memcheck's leak checker and expected-output configuration.

## Integration Points

It integrates with Memcheck tests that validate leak classification, aggregation, and output filtering. The one allocation site and fixed iteration count make the expected leak count simple.

## Risks

Aggressive optimization could theoretically remove unused allocations only if it can prove `malloc` has no observable behavior; normal C compilers must preserve the calls. The report shape may differ if allocator wrappers aggregate allocations differently. Since all pointers are lost, the test intentionally leaves process cleanup to Memcheck.

## Test/Build Signals

Build success is trivial. Runtime exits zero. Under Memcheck with leak checking enabled, the expected signal is 1000 bytes in 1000 definitely-lost blocks from the `malloc(1)` site, subject to the exact leak-summary format used by the test harness.
