# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/task_if0-depend.c

## Purpose

Tests an undeferred `if(0)` task that also has a dependence. OMPT should report dependence metadata and task type flags showing an undeferred/taskwait-style task, then emit task end immediately.

## Important APIs/Data Structures

- A normal `depend(out : x)` task creates the producer dependence.
- `#pragma omp task if(0) depend(in : x)` creates the undeferred dependent task.
- `print_fuzzy_address()` and `print_ids()` provide source-address and implicit task context.

## Control Flow

The master creates an output-dependent task, prints the first task's return address, then creates an `if(0)` input-dependent task and prints a second return address. FileCheck verifies both dependence records and that the second task has the expected undeferred/mergeable task type flags and ends promptly.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `%sort-threads`, and FileCheck.

## Integration Points

Covers a corner where task dependency handling intersects with undeferred task execution and task-end callbacks.

## Risks

The numeric combined task flags are brittle across OMPT/runtime changes. Return-address checks assume stable codegen offsets.

## Test/Build Signals

Passes when both tasks report `has_dependences=yes`, dependence arrays share the same `x` address with inout/in types, and the `if(0)` task emits an immediate task end.
