# Research: sources/llvm-project/offload/tools/offload-tblgen/PrintGen.cpp

## Purpose
Generator for `OffloadPrint.hpp`, the tracing/diagnostic print helpers for liboffload API values and function parameter structs.

## Important APIs/data structures
Processes enums, typed enums, structs, handles, and functions; emits `operator<<`, `printPtr`, `printTagged`, handle traits, result printing, and param-struct printers.

## Control flow
`EmitOffloadPrintHeader` emits common includes/templates, handle overloads, enum printers, result printer, struct printers, function param printers, and the final `printPtr` helper.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
Print generation has several type-classification paths: handles, pointers, function pointers, ranged arrays, and type-tagged buffers. Incorrect classification can break tracing or dereference invalid pointers.

## Test/build signals
Covered by `print_enum.td`, `print_function.td`, `functions_ranged_param.td`, and `type_tagged_enum.td` lit checks.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/PrintGen.cpp` (270 source lines) from work item `group_006395`.
