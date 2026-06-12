# Research: sources/llvm-project/mlir/include/mlir/TableGen/Argument.h

## Purpose
This header defines wrapper types for MLIR operation arguments in TableGen backends.

## Important APIs/Data Structures
`NamedAttribute` pairs an attribute name with an `Attribute` wrapper. `NamedTypeConstraint` pairs an operand or result name with a `TypeConstraint` and exposes helpers for predicate, optional, variadic, variadic-of-variadic, and variable-length classification. `Argument` is a `PointerUnion` over `NamedAttribute *`, `NamedProperty *`, and `NamedTypeConstraint *`.

## Control Flow
`Operator` parses TableGen op records into operand, attribute, property, and result vectors. Backends iterate `Argument` values to generate builders, adaptors, parsers, printers, verifiers, and accessors.

## Dependencies
It depends on TableGen wrappers for attributes, properties, and types, LLVM `PointerUnion`, and strings.

## Integration Points
This is consumed heavily by `Operator.h` and downstream op emission code. It unifies operands, attributes, and properties where code generation needs argument-order behavior.

## Risks
`Argument` stores raw pointers to elements owned by `Operator` vectors, so vector lifetime and reallocation must be managed before exposing ranges. Optional and variadic classification must match ODS definitions.

## Test/Build Signals
Tests should parse ops with operands, optional operands, variadic operands, attributes, and properties, then verify argument ordering and generated accessor/verifier behavior.
