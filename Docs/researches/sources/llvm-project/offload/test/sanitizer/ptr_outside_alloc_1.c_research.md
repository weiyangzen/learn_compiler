# Research: sources/llvm-project/offload/test/sanitizer/ptr_outside_alloc_1.c

## Purpose
GPU sanitizer regression test for a device memory fault just before a host-issued allocation created through `llvm_omp_target_alloc_host`.

## Important APIs/data structures
Declares `llvm_omp_target_alloc_host`/`llvm_omp_target_free_host`, uses `omp_get_default_device`, maps a device pointer back to the host, and then dereferences `P[-4]` on the device.

## Control flow
Allocate a 1 GiB host allocation known to the offload runtime, capture its device pointer in a target region, then launch another target region that writes before the allocation base.

## Dependencies
Depends on OpenMP offload compilation/run substitutions, libomptarget GPU plugins, GPU memory-fault/trap reporting, FileCheck, and backend `UNSUPPORTED` feature gates in the file.

## Integration points
Integrated into the offload lit sanitizer suite as a negative test for runtime diagnostics; it protects libomptarget error reporting rather than normal computation.

## Risks
The closest-allocation diagnostic is page-distance sensitive and excludes several backends. The test requires allocation-trace mode to explain the fault and can be affected by GPU memory-fault behavior.

## Test/build signals
RUN lines compare no-trace guidance with `OFFLOAD_TRACK_ALLOCATION_TRACES=1`; checks require “does not point into any allocation,” closest allocation distance, and last allocation size.

## Source notes
This report covers only `sources/llvm-project/offload/test/sanitizer/ptr_outside_alloc_1.c` (39 source lines) from work item `group_006395`.
