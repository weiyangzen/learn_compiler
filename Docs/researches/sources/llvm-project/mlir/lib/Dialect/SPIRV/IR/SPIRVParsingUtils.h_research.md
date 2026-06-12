# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVParsingUtils.h

## Purpose
This header declares common SPIR-V parsing helpers and attribute-name constants used by custom SPIR-V operation and type assembly code.

## Important APIs/data structures
`AttrNames` defines constants such as `cluster_size`, `control`, `fn`, and `spec_id`. Template helpers include `getStrArrayAttrForEnumList`, keyword and string enum parsers, and overloads that also add enum attributes to an `OperationState`. It declares `parseVariableDecorations`.

## Control Flow
Enum parsing helpers read either a keyword or string attribute, call `spirv::symbolizeEnum`, report diagnostics on unknown values, and optionally store a typed enum attribute in an operation state under the enum's default attribute name. `getStrArrayAttrForEnumList` converts enum values to a string array attribute using a caller-provided stringify callback.

## Dependencies
It depends on `SPIRVAttributes.h`, MLIR builders/op definition/op implementation headers, LLVM array/function/string utilities, and C++ type traits.

## Integration Points
`SPIRVDialect.cpp`, `SPIRVOps.cpp`, `SPIRVOpDefinition.cpp`, and `SPIRVParsingUtils.cpp` use these helpers to keep enum parsing and attribute naming consistent across module, execution mode, function control, image operands, and variable decoration syntax.

## Risks
Template helpers assume enum classes and generated `symbolizeEnum`/`attributeName` support exist. Error messages include default attribute names, so changing naming conventions impacts diagnostics and textual forms. String-attribute and keyword forms are distinct; using the wrong helper changes accepted syntax.

## Test/build signals
Build catches missing enum traits or incompatible generated enum attributes. Parser tests should exercise valid and invalid enum spellings for both keyword and quoted string syntaxes, and confirm that parsed attributes have the expected enum attribute classes.
