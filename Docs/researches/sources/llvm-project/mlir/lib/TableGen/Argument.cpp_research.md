# Research: sources/llvm-project/mlir/lib/TableGen/Argument.cpp

## Purpose
Implements simple accessors for named type constraints used by MLIR TableGen operator argument modeling.

## Important APIs/data structures
`NamedTypeConstraint` forwards `hasPredicate`, `isOptional`, `isVariadic`, and `isVariadicOfVariadic` to the underlying `Constraint`.

## Control Flow
Each function is a direct query wrapper with no additional branching beyond checking whether the predicate is null.

## Dependencies
Depends on `mlir/TableGen/Argument.h` and the TableGen constraint abstraction reachable through that header.

## Integration Points
Used by TableGen code generators that inspect operand/result constraints when emitting operation C++ APIs or docs.

## Risks
The file is intentionally thin; correctness depends on the underlying `Constraint` implementation and TableGen record data.

## Test/build signals
Covered by TableGen generator tests that exercise optional/variadic argument constraints and predicate-aware code generation.
