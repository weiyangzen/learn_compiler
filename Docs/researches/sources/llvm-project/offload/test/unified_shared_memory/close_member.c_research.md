# Research: sources/llvm-project/offload/test/unified_shared_memory/close_member.c

## Purpose
Struct-member regression test for deleting/copying close-mapped data under unified shared memory.

## Important APIs/data structures
Uses a small `struct S`, `target enter data map(close,to:s)`, `target map(alloc:s)`, `target exit data map(from:s.x,s.y)`, and `omp_target_is_present`.

## Control flow
Copies a struct to device memory, mutates its members on the device, exits data through member mappings, then validates host member values and absence of the struct mapping.

## Dependencies
Depends on OpenMP unified shared memory support, libomptarget runtime APIs, lit substitutions, FileCheck, and backend feature gates such as `unified_shared_memory`.

## Integration points
Integrated into the OpenMP offload lit suite for unified shared memory semantics and runtime mapping behavior.

## Risks
Targets a special runtime path where struct members are transferred before deleting the parent allocation; regressions can appear only in member mapping cases.

## Test/build signals
Checks `s.x=11, s.y=21` and `present: 0`.

## Source notes
This report covers only `sources/llvm-project/offload/test/unified_shared_memory/close_member.c` (41 source lines) from work item `group_006395`.
