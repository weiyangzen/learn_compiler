# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/TypeHeaderDecl.txt

## Purpose
Template for the generated dialect-wide base type class declaration.

## Important APIs/data structures
Defines `__DIALECT_BASE_TYPE_NAME__ : public ::mlir::Type`, forwards constructors with `using Type::Type`, declares `classof`, and emits `MLIR_DECLARE_EXPLICIT_TYPE_ID`.

## Control Flow
Rendered after the dialect declaration and before individual type declarations, making the base available to every generated type class.

## Dependencies
Depends on MLIR `Type` and explicit type ID macros.

## Integration Points
Individual generated types inherit through this base class, and `TypeHeaderDef.txt` implements the dialect membership test.

## Risks
The base class is minimal; all semantic validation is pushed to the generated dialect/type parser path. Incorrect `classof` implementation in the matching definition affects all generated types.

## Test/build signals
Compile checks should validate the base type ID and inheritance chain. Type query tests should check that generated types satisfy the base type `classof` predicate.
