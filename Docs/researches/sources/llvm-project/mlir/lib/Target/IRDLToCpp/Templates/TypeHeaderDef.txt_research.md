# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/TypeHeaderDef.txt

## Purpose
Template for the generated dialect base type `classof` implementation.

## Important APIs/data structures
Implements `__DIALECT_BASE_TYPE_NAME__::classof(Type type)` by checking `llvm::isa<__DIALECT_CPP_NAME__>(type.getDialect())`.

## Control Flow
Rendered at the start of the definition macro block before individual type parser/printer definitions.

## Dependencies
Requires the generated dialect class and LLVM casting support to be visible.

## Integration Points
Connects the generated base type class to dialect ownership, allowing all types owned by the generated dialect to be treated as base dialect types.

## Risks
The predicate accepts any type whose dialect is the generated dialect, not only generated IRDL types. That is usually consistent with dialect base types but may be broad if handwritten types are mixed in later.

## Test/build signals
Type class tests should verify positive matches for generated types and negative matches for types from other dialects.
