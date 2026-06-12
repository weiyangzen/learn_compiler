# Research: sources/llvm-project/offload/test/tools/offload-tblgen/type_tagged_enum.td

## Purpose
TableGen lit test for type-tagged enums and `TypeTaggedParam` printing support.

## Important APIs/data structures
Defines a typed enum with `TaggedEtor` values (`uint32_t`, `char[]`, and handle), plus a function whose `void*` output is interpreted by `TypeInfo<"PropName", "PropSize">`.

## Control flow
API generation should annotate enumerators with tagged types; print-header generation should create `printTagged` specialization and route the function parameter printer through it.

## Dependencies
Depends on `APIDefs.td`, `offload-tblgen`, LLVM lit/FileCheck, and the generator implementation under `offload/tools/offload-tblgen`.

## Integration points
Integrated with the `offload-tblgen` test suite and guards generated liboffload headers, wrappers, exports, or tracing helpers.

## Risks
Type tags cross-link enum values, output pointer type, and size parameter by string names; stale names can silently generate wrong diagnostics.

## Test/build signals
Checks tagged comments in the enum, generated `printTagged` cases for scalar/string/handle forms, and function params printing through `printTagged`.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/offload-tblgen/type_tagged_enum.td` (73 source lines) from work item `group_006395`.
