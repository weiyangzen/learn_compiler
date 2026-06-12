# Research: sources/llvm-project/offload/test/unified_shared_memory/api.c

## Purpose
End-to-end unified shared memory test for OpenMP target allocation, target memcpy, pointer association, presence queries, and disassociation.

## Important APIs/data structures
Exercises `omp_target_alloc`, `omp_target_free`, `omp_target_memcpy`, `omp_target_associate_ptr`, `omp_target_disassociate_ptr`, `omp_target_is_present`, and `#pragma omp requires unified_shared_memory`.

## Control flow
Initializes arrays, copies two arrays to device allocations, computes a third array on the device, validates host results, then associates host arrays with device pointers and repeats the computation through target data mapping.

## Dependencies
Depends on OpenMP unified shared memory support, libomptarget runtime APIs, lit substitutions, FileCheck, and backend feature gates such as `unified_shared_memory`.

## Integration points
Integrated into the OpenMP offload lit suite for unified shared memory semantics and runtime mapping behavior.

## Risks
Requires hardware/runtime support for unified shared memory and uses `HSA_XNACK=1`; behavior is backend-specific and disabled for Intel GPU.

## Test/build signals
Checks initial/num device output, successful allocation and association, presence states inside target data, successful disassociation, and final arithmetic validation.

## Source notes
This report covers only `sources/llvm-project/offload/test/unified_shared_memory/api.c` (159 source lines) from work item `group_006395`.
