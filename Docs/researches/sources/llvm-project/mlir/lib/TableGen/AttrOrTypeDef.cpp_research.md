# Research: sources/llvm-project/mlir/lib/TableGen/AttrOrTypeDef.cpp

## Purpose
Implements TableGen wrapper classes for MLIR attribute/type definitions, builders, traits, and parameters.

## Important APIs/data structures
`AttrOrTypeBuilder` exposes builder return type and inferred context flag. `AttrOrTypeDef` stores the backing record, parsed builders, traits, and parameters. `AttrDef` and `TypeDef` specialize name/type fields. `AttrOrTypeParameter` exposes C++ type/storage/accessor/parser/printer/default/constraint metadata.

## Control Flow
The `AttrOrTypeDef` constructor validates builders, recursively expands interface base traits, parses parameter DAG entries, and enforces mnemonic/assembly-format invariants. Parameter accessors inspect either string initializers or def initializers and fatal-error on missing required fields.

## Dependencies
Depends on `AttrOrTypeDef.h`, `Dialect.h`, LLVM function extras, pointer sets, string extras, TableGen records/errors, and trait/constraint abstractions from MLIR TableGen.

## Integration Points
Used by attribute/type definition generators that emit storage classes, builders, accessors, parsers, printers, verifiers, and docs.

## Risks
Invalid TableGen records can trigger fatal errors during generator execution. Assembly format requires generated accessors, and mnemonic usage is tightly validated.

## Test/build signals
ODS/TableGen tests should cover builder parameter naming/default ordering, trait expansion, mnemonic/format validation, parameter field extraction, and verifier generation conditions.
