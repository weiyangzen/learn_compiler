# Research: sources/llvm-project/mlir/include/mlir/TableGen/Attribute.h

## Purpose
This header declares TableGen wrappers for MLIR attribute constraints, concrete attribute records, and constant attributes.

## Important APIs/Data Structures
`AttrConstraint` extends `Constraint` with subclass checks. `Attribute` exposes storage type, return type, typed attribute value type, conversion templates, constant-buildability, constant builder templates, base attributes, default and optional state, derived/type/symbol/enum classifications, attr def name, derived code body, dialect, and underlying record. `ConstantAttr` wraps a constant attribute definition and exposes its `Attribute` and constant value. `inferTypeOpInterface` names the infer type operation interface.

## Control Flow
Backends construct `Attribute` wrappers from record or def init nodes, query their properties, and generate verifier, builder, parser, printer, and accessor code. Constant attributes feed pattern and op generation when literal attributes can be built.

## Dependencies
It depends on `LLVM.h`, `Constraint.h`, and TableGen record classes.

## Integration Points
`Argument.h`, `Operator.h`, enum generation, pattern generation, and verifier emission use these wrappers to reason about attributes in ODS.

## Risks
Attribute wrappers often represent constraints rather than concrete runtime attributes. Default, optional, and derived attributes need different generated storage behavior. Raw builder templates must substitute `$builder` and `$0` correctly.

## Test/Build Signals
Tests should cover optional/default-valued attributes, typed attributes, derived attributes, enum attributes, symbol references, constant builders, and generated verifier diagnostics.
