# Research: sources/llvm-project/offload/test/unified_shared_memory/close_manual.c

## Purpose
Manual runtime-call regression test for the low-level CLOSE map-type bit under unified shared memory.

## Important APIs/data structures
Declares `__tgt_target_data_begin` and `__tgt_target_data_end`, passes map type bits `OMP_TGT_MAPTYPE_CLOSE | OMP_TGT_MAPTYPE_TO`, and observes the result through `use_device_ptr`.

## Control flow
Loads the target runtime with a dummy target region, constructs raw mapping arrays, calls begin/end manually, and checks whether `use_device_ptr(a)` exposes a device address distinct from the host allocation.

## Dependencies
Depends on OpenMP unified shared memory support, libomptarget runtime APIs, lit substitutions, FileCheck, and backend feature gates such as `unified_shared_memory`.

## Integration points
Integrated into the OpenMP offload lit suite for unified shared memory semantics and runtime mapping behavior.

## Risks
Hard-codes runtime map-type numeric values, so it is sensitive to ABI bit changes. It intentionally bypasses Clang lowering to isolate libomptarget behavior.

## Test/build signals
Compile-run-check expects `a was copied to the device` and `Done!`.

## Source notes
This report covers only `sources/llvm-project/offload/test/unified_shared_memory/close_manual.c` (79 source lines) from work item `group_006395`.
