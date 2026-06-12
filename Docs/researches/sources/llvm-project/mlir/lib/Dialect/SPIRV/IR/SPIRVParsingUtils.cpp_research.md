# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVParsingUtils.cpp

## Purpose
This file implements shared parsing for SPIR-V variable decorations in custom operation assembly.

## Important APIs/data structures
The exported implementation is `spirv::parseVariableDecorations(OpAsmParser &, OperationState &)`. It uses decoration names for `BuiltIn`, `DescriptorSet`, and `Binding`, converted to snake_case attribute names.

## Control Flow
Parsing first looks for the optional `bind(...)` form and records descriptor set and binding as i32 attributes. If no binding form is present, it looks for a built-in decoration form and records a string attribute. It then parses any remaining optional attribute dictionary into the operation state.

## Dependencies
It depends on `SPIRVParsingUtils.h` and LLVM string-case conversion utilities. It also relies on generated enum stringification through included SPIR-V headers.

## Integration Points
`SPIRVOps.cpp` uses this helper when parsing `spirv.GlobalVariableOp`. The paired printer is `printVariableDecorations`, so textual IR for globals depends on these two helpers staying consistent.

## Risks
The parser treats `bind` and `built_in` as mutually exclusive leading decorations in this compact syntax. Adding new compact decorations requires coordination with `printVariableDecorations` and with verifier expectations for variable attributes.

## Test/build signals
Parser/printer tests for `spirv.GlobalVariableOp` should cover `bind`, `built_in`, additional attribute dictionaries, and invalid attribute types. Build validates the function declaration from the header.
