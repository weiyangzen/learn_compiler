# Research: sources/llvm-project/offload/tools/offload-tblgen/DocGen.cpp

## Purpose
Generator for Sphinx/reStructuredText documentation for the liboffload API records.

## Important APIs/data structures
Uses record wrappers for macros, typedefs, handles, function-pointer typedefs, enums, structs, and functions; helper functions format C signatures and inline-code condition text.

## Control flow
`EmitOffloadDoc` emits sections by API category and sends each matching record to a `process*` function that writes `.. c:*::` directives, descriptions, params, returns, and enum/member entries.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
Documentation links and C-domain directives depend on generated spelling. It does not enforce ABI correctness itself, so it must stay aligned with `APIGen.cpp` and record wrappers.

## Test/build signals
Built into `offload-tblgen`; direct lit coverage is through generator action availability and any docs-generation tests that compare emitted text.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/DocGen.cpp` (199 source lines) from work item `group_006395`.
