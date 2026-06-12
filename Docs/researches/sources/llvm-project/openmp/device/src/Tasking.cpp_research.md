# Research: sources/llvm-project/openmp/device/src/Tasking.cpp

## Purpose
This file implements simplified OpenMP task support for the device runtime, mostly executing tasks immediately while preserving data-environment state where needed.

## Important APIs/Data Structures
It uses `TaskDescriptorTy` from `DeviceTypes.h` and exports `__kmpc_omp_task_alloc`, `__kmpc_omp_task`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_task_begin_if0`, `__kmpc_omp_task_complete_if0`, task wait/group/yield stubs, `__kmpc_taskloop`, `omp_in_final`, and `omp_get_max_task_priority`.

## Control Flow
Task allocation creates one global allocation containing descriptor/private storage and shared payload. Task execution enters a data environment, invokes the task function immediately, frees the descriptor, and returns success. `if0` begin/complete manually enter/exit data environments. Taskloop skips empty ranges and otherwise executes the single generated task immediately.

## Dependencies
It depends on device utilities for alignment/pointer arithmetic and state memory/data-environment helpers.

## Integration Points
Compiler-emitted task constructs on device route through these `__kmpc_*` entry points. State interaction ensures ICV modifications inside tasks do not contaminate the enclosing context.

## Risks
This is not a full asynchronous task scheduler. Dependencies, taskgroup, wait, and yield are mostly no-ops, so semantics are limited to immediate execution paths.

## Test/Build Signals
Basic target task constructs that can be serialized should pass. Tests requiring real dependency scheduling or task priorities would expose limitations.
