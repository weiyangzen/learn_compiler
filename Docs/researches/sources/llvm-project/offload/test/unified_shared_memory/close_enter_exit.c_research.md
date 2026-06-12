# Research: sources/llvm-project/offload/test/unified_shared_memory/close_enter_exit.c

## Purpose
Tests how the OpenMP `close` map modifier changes address selection and data movement under unified shared memory across target data and enter/exit data constructs.

## Important APIs/data structures
Uses `map(close,...)`, `use_device_ptr`, `target enter data`, `target exit data`, `omp_target_is_present`, and unified shared memory requires.

## Control flow
Compares non-close versus close mappings, compares `use_device_ptr` behavior, then enters data with `close`, modifies data on device, exits data without repeating `close`, and validates copy-back/delete behavior.

## Dependencies
Depends on OpenMP unified shared memory support, libomptarget runtime APIs, lit substitutions, FileCheck, and backend feature gates such as `unified_shared_memory`.

## Integration points
Integrated into the OpenMP offload lit suite for unified shared memory semantics and runtime mapping behavior.

## Risks
Checks pointer identity, which is inherently backend/runtime-policy dependent. The test documents that exit logic must inspect actual allocation state, not only the source modifier.

## Test/build signals
FileCheck expects host-address reuse without `close`, distinct device addresses with `close`, copied-back `a[0]=99`, absence after exit, and `Done!`.

## Source notes
This report covers only `sources/llvm-project/offload/test/unified_shared_memory/close_enter_exit.c` (109 source lines) from work item `group_006395`.
