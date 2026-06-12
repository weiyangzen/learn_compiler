# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/TypeDef.txt

## Purpose
Template for generated type ID definitions and dialect type parser/printer implementations.

## Important APIs/data structures
Expands `__TYPE_DEFINES__`, `generatedTypeParser`, `generatedTypePrinter`, `__DIALECT_CPP_NAME__::parseType`, and `__DIALECT_CPP_NAME__::printType`.

## Control Flow
Rendered during dialect definition generation after all type names are known. Parser cases construct singleton storage-less types, while printer cases dispatch with `TypeSwitch`.

## Dependencies
Requires generated type classes, dialect class declaration, MLIR assembly parser/printer APIs, `OptionalParseResult`, and LLVM `TypeSwitch`.

## Integration Points
Implements the parse/print hooks declared by `DialectDecl.txt` and is the only generated path that maps textual type mnemonics to generated type classes.

## Risks
Unknown type diagnostics have a formatting typo with double spaces, and all generated types are parameterless. Missing or duplicate mnemonics would affect parser switch behavior.

## Test/build signals
Round-trip assembly tests for generated types are the strongest signal. Build should also catch missing type ID definitions and invalid namespace-qualified type names.
