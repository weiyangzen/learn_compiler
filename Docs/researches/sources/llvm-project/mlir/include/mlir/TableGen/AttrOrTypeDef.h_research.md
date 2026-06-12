# Research: sources/llvm-project/mlir/include/mlir/TableGen/AttrOrTypeDef.h

## Purpose
This header declares TableGen wrapper classes for MLIR attribute and type definitions.

## Important APIs/Data Structures
`AttrOrTypeBuilder` extends `Builder` with optional return type and inferred-context detection. `AttrOrTypeParameter` wraps parameter DAG entries and exposes name, accessor, allocator, comparator, C++ types, parser/printer, constraints, syntax, optional/default metadata, and underlying init. `AttributeSelfTypeParameter` marks attribute value type parameters. `AttrOrTypeDef` wraps common definition metadata, parameters, builders, traits, storage names, assembly format, verification, aliases, and extra code. `AttrDef` and `TypeDef` specialize unique attribute and type names.

## Control Flow
TableGen backends construct wrappers from records, inspect parameters and flags, and emit storage classes, accessors, builders, parsers, printers, verifiers, and documentation.

## Dependencies
It depends on `LLVM.h`, `Builder.h`, `Constraint.h`, `Trait.h`, and LLVM TableGen record classes.

## Integration Points
It is central to attr/type definition generators and dialect documentation generators. Dialect wrappers connect definitions back to owning dialects.

## Risks
Many methods return non-owning `StringRef` data from TableGen records. Optional/default parameter semantics must align with generated parser and storage code. Custom allocator/comparator snippets are raw C++ code and can break generated output.

## Test/Build Signals
Tests should generate attrs and types with parameters, optional/default values, custom assembly formats, generated storage, custom storage constructors, traits, builders, and verification declarations.
