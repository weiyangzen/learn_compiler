# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/TypeDecl.txt

## Purpose
Template for generated dialect type class declarations.

## Important APIs/data structures
Defines `__TYPE_CPP_NAME__` as a `Type::TypeBase` over `__DIALECT_BASE_TYPE_NAME__`, exposes `name`, `dialectName`, `getMnemonic`, and declares an explicit type ID.

## Control Flow
Rendered for every `irdl::TypeOp` in the declaration macro block after dialect/base type declarations are emitted.

## Dependencies
Requires MLIR `Type`, `TypeStorage`, LLVM `StringLiteral`, and the generated dialect base type class from `TypeHeaderDecl.txt`.

## Integration Points
Generated type names feed `DialectDef.txt` registration and `TypeDef.txt` parser/printer cases.

## Risks
The storage is always `TypeStorage`, so parameterized IRDL types are not represented. The mnemonic is the raw IRDL symbol name and must remain parseable in MLIR assembly.

## Test/build signals
Build tests should check type ID declaration and `TypeBase` inheritance. Translation tests should cover generation of type mnemonic constants and namespace qualification.
