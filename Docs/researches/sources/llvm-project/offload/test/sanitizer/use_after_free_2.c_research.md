# Research: sources/llvm-project/offload/test/sanitizer/use_after_free_2.c

## Purpose
GPU sanitizer regression test for use-after-free after an OpenMP mapped `malloc` allocation leaves its mapping lifetime.

## Important APIs/data structures
Uses `malloc`, `#pragma omp target map(A[:N]) map(from:P)`, and a subsequent target write through the saved device pointer.

## Control flow
Map a 1 GiB host allocation, save a midpoint device pointer, exit the target region so the mapped allocation is released, then dereference the stale pointer in a new target region.

## Dependencies
Depends on OpenMP offload compilation/run substitutions, libomptarget GPU plugins, GPU memory-fault/trap reporting, FileCheck, and backend `UNSUPPORTED` feature gates in the file.

## Integration points
Integrated into the offload lit sanitizer suite as a negative test for runtime diagnostics; it protects libomptarget error reporting rather than normal computation.

## Risks
Large allocation memory pooling can hide reuse errors, so the file explicitly excludes that feature. Fault diagnostics depend on preserved allocation/deallocation history.

## Test/build signals
FileCheck requires a GPU memory fault, prior-allocation classification, last deallocation, and the original 1 GiB allocation record.

## Source notes
This report covers only `sources/llvm-project/offload/test/sanitizer/use_after_free_2.c` (34 source lines) from work item `group_006395`.
