# Research: sources/llvm-project/offload/tools/offload-tblgen/GenCommon.hpp

## Purpose
Shared constants and small helpers used by all offload TableGen generators.

## Important APIs/data structures
Defines indentation macros, generated file headers/footers, API prefixes `ol`/`OL`, `MakeParamComment`, and `getHandleImplName`.

## Control flow
Included by generator translation units so they can emit consistent comments, C header framing, and handle implementation type names.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
A small string change here affects many generated files and FileCheck expectations. `getHandleImplName` assumes handle names end in `_handle_t`.

## Test/build signals
Indirectly covered by every offload-tblgen lit test and by CMake builds that compile generated headers.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/GenCommon.hpp` (72 source lines) from work item `group_006395`.
