# Research: sources/valgrind/memcheck/tests/nanoleak2.c

## Purpose
Regression test for suppression generation behavior with reachable leaks that are not shown under certain leak options.

## Important APIs/data structures
Uses global pointer `a`, `malloc`, and a reachable heap allocation.

## Control flow
Allocates 1000 bytes into a global, writes and returns the first element, leaving the allocation reachable at exit.

## Dependencies
Depends on Memcheck leak-check and suppression-generation command-line behavior rather than special source APIs.

## Integration points
Connects leak classification, `--gen-suppressions`, and `--show-reachable`/`--leak-check` output policy.

## Risks
The source intentionally leaks reachable memory; test behavior depends strongly on `.vgtest` options outside this file.

## Test/build signals
Under the intended Memcheck options, reachable leaks should not cause an interactive suppression prompt for hidden errors.
