# Research: sources/llvm-project/offload/tools/offload-tblgen/APIGen.cpp

## Purpose
Generator for public liboffload C API header content from TableGen records.

## Important APIs/data structures
Processes `MacroRec`, `HandleRec`, `EnumRec`, `TypedefRec`, `FptrTypedefRec`, `StructRec`, and `FunctionRec`; emits comments, typedefs, enums, param structs, function prototypes, and `WithCodeLoc` variants.

## Control flow
`EmitOffloadAPI` prints common headers, groups records by TableGen class, and delegates each record to a `Process*` helper. Function emission writes docs, returns, parameter comments, signatures, parameter structs, and code-location variants.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
Generated ABI spelling is controlled here; naming-convention assumptions such as handle suffixes and enum prefixes can produce invalid public headers. Documentation formatting is also covered by lit tests.

## Test/build signals
Covered by offload-tblgen lit files such as `functions_basic.td`, `functions_code_loc.td`, `default_returns.td`, `print_function.td`, and `type_tagged_enum.td`.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/APIGen.cpp` (250 source lines) from work item `group_006395`.
