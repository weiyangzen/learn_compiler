# Research: sources/llvm-project/offload/tools/offload-tblgen/Generators.hpp

## Purpose
Central declaration header for all offload TableGen backend entry functions.

## Important APIs/data structures
Declares `EmitOffloadAPI`, `EmitOffloadDoc`, `EmitOffloadFuncNames`, `EmitOffloadImplFuncDecls`, `EmitOffloadEntryPoints`, `EmitOffloadPrintHeader`, `EmitOffloadExports`, `EmitOffloadErrcodes`, and `EmitOffloadInfo`.

## Control flow
`offload-tblgen.cpp` includes this header and dispatches selected command-line actions to the corresponding emitter implemented in other translation units.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
Adding a generator action requires keeping this declaration list, implementation files, CMake sources, and command-line dispatch synchronized.

## Test/build signals
Compile-time signal: missing or mismatched declarations fail the `offload-tblgen` target build.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/Generators.hpp` (27 source lines) from work item `group_006395`.
