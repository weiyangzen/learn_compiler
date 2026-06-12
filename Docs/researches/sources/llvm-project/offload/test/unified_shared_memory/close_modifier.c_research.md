# Research: sources/llvm-project/offload/test/unified_shared_memory/close_modifier.c

## Purpose
Tests the `close` modifier semantics for heap and stack arrays under unified shared memory, including host invisibility for `to` mappings and copy-back for `tofrom` mappings.

## Important APIs/data structures
Uses `malloc`, stack arrays, `map(close,to:...)`, `map(close,tofrom:...)`, address capture through mapped pointer variables, and OpenMP unified shared memory.

## Control flow
First target region updates close-mapped `to` data and verifies host values did not change; second target region uses `tofrom`, validates incoming values, updates on device, and checks host copy-back.

## Dependencies
Depends on OpenMP unified shared memory support, libomptarget runtime APIs, lit substitutions, FileCheck, and backend feature gates such as `unified_shared_memory`.

## Integration points
Integrated into the OpenMP offload lit suite for unified shared memory semantics and runtime mapping behavior.

## Risks
Disabled on several GPU backends because address/copy semantics or crashes are known unstable. The file is sensitive to USM policy and close-map lowering.

## Test/build signals
Checks distinct device addresses, unchanged host values after `to`, correct device input values, updated host values after `tofrom`, and `Done!`.

## Source notes
This report covers only `sources/llvm-project/offload/test/unified_shared_memory/close_modifier.c` (138 source lines) from work item `group_006395`.
