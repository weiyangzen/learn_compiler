# Research: sources/llvm-project/offload/test/sanitizer/ptr_outside_alloc_2.c

## Purpose
GPU sanitizer regression test for a one-past-the-end write through an OpenMP-mapped host allocation.

## Important APIs/data structures
Uses `malloc`, `#pragma omp target map(A[:N])`, and an out-of-bounds `A[N]` device write under allocation-trace reporting.

## Control flow
Allocate a 1 GiB array on the host, map it to the device for the target region, and write one byte past the mapped extent to force the runtime fault classifier.

## Dependencies
Depends on OpenMP offload compilation/run substitutions, libomptarget GPU plugins, GPU memory-fault/trap reporting, FileCheck, and backend `UNSUPPORTED` feature gates in the file.

## Integration points
Integrated into the offload lit sanitizer suite as a negative test for runtime diagnostics; it protects libomptarget error reporting rather than normal computation.

## Risks
Depends on large allocation behavior, GPU fault precision, and allocation tracking. It is disabled for NVIDIA and Intel GPU configurations listed in the source.

## Test/build signals
FileCheck requires a GPU memory access fault, “does not point into any allocation,” closest allocation distance of one byte, and the 1 GiB allocation size.

## Source notes
This report covers only `sources/llvm-project/offload/test/sanitizer/ptr_outside_alloc_2.c` (25 source lines) from work item `group_006395`.
