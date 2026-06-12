# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/dependences_mutexinoutset.c

## Purpose

Extends task dependence coverage to `mutexinoutset`. It creates out, mutexinoutset, and in tasks on the same variable and verifies OMPT reports the correct dependence types.

## Important APIs/Data Structures

- `depend(out : x)`, `depend(mutexinoutset : x)`, and `depend(in : x)` clauses drive the test.
- `delay(100)` keeps early tasks active long enough for ordering-sensitive dependence behavior.
- `print_ids()` and `print_fuzzy_address()` expose task context and code pointers.

## Control Flow

A master thread in a two-thread region prints `x`'s address, creates an out task, then a mutexinoutset task, then an input task. FileCheck captures all three task-create events and their dependence arrays, expecting `inout`, `mutexinoutset`, and `in` respectively.

## Dependencies

Requires OMPT and compiler support for `mutexinoutset`; older GCC/Clang versions are unsupported and ICC is XFAIL. Uses `callback.h`, `<omp.h>`, `<math.h>`, and `<unistd.h>`.

## Integration Points

Covers a newer OpenMP task-dependence kind in the OMPT dependence callback path.

## Risks

Compiler support is version-gated. Runtime dependence ordering must keep mutex-inout-set tasks mutually exclusive while still reporting the dependence type accurately.

## Test/Build Signals

Success is three task-create events with `has_dependences=yes`, dependence records for the same `x` address with the expected types, and stable implicit task frame data.
