# Research: sources/llvm-project/offload/test/tools/offload-tblgen/print_function.td

## Purpose
Print-header/API test for generated function parameter structs and parameter tracing output.

## Important APIs/data structures
Defines a handle and `FunctionA` with value, handle, and pointer parameters; runs `-gen-api` and `-gen-print-header`.

## Control flow
API generation should create `function_a_params_t` with pointer-to-argument fields; print generation should emit an `operator<<` that prints values directly and handles/pointers via `printPtr`.

## Dependencies
Depends on `APIDefs.td`, `offload-tblgen`, LLVM lit/FileCheck, and the generator implementation under `offload/tools/offload-tblgen`.

## Integration points
Integrated with the `offload-tblgen` test suite and guards generated liboffload headers, wrappers, exports, or tracing helpers.

## Risks
Tracing relies on exact field indirection (`pParam*`) and type classification. Misclassifying handles or pointer parameters yields bad trace output.

## Test/build signals
Checks struct field types and print output for `.ParamValue`, `.ParamHandle`, and `.ParamPointer`.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/offload-tblgen/print_function.td` (36 source lines) from work item `group_006395`.
