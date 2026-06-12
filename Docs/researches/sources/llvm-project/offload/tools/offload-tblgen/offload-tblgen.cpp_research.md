# Research: sources/llvm-project/offload/tools/offload-tblgen/offload-tblgen.cpp

## Purpose
Main program and action dispatcher for the `offload-tblgen` TableGen backend.

## Important APIs/data structures
Defines `ActionType`, LLVM `cl::opt<ActionType> Action`, `OffloadTableGenMain`, `OffloadTblgenMain`, and the normal `main` unless `LLVM_OFFLOAD_TABLEGEN_MAIN` is disabled.

## Control flow
Parse command-line options, let LLVM TableGen parse records, then switch on the selected `-gen-*` action and invoke the matching emitter.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
Action names are external test/build contracts. Adding or renaming a generator action must align with lit substitutions, CMake invocations, and `Generators.hpp` declarations.

## Test/build signals
Every `%offload-tblgen -gen-*` lit test exercises this dispatcher; the target build verifies linkage of all generator functions.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/offload-tblgen.cpp` (118 source lines) from work item `group_006395`.
