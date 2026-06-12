# Research: sources/llvm-project/offload/test/tools/offload-tblgen/functions_code_loc.td

## Purpose
TableGen lit test ensuring every generated function also gets a `WithCodeLoc` API variant.

## Important APIs/data structures
Defines a normal `FunctionA`; runs API, export, and function-name generation actions.

## Control flow
The generator should emit both `FunctionA` and `FunctionAWithCodeLoc` declarations/exports/macros from a single function record.

## Dependencies
Depends on `APIDefs.td`, `offload-tblgen`, LLVM lit/FileCheck, and the generator implementation under `offload/tools/offload-tblgen`.

## Integration points
Integrated with the `offload-tblgen` test suite and guards generated liboffload headers, wrappers, exports, or tracing helpers.

## Risks
Code-location variants are mechanically generated and easy to omit when changing function emission or export generation.

## Test/build signals
FileCheck DAGs require both API signatures plus `FunctionAWithCodeLoc` in exports and `OFFLOAD_FUNC(FunctionAWithCodeLoc)`.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/offload-tblgen/functions_code_loc.td` (25 source lines) from work item `group_006395`.
