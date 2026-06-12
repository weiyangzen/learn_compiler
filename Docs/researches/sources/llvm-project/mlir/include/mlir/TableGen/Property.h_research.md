# Research: sources/llvm-project/mlir/include/mlir/TableGen/Property.h

## Purpose
Models MLIR operation properties declared in TableGen, including storage/interface type conversions, parsing/printing hooks, bytecode hooks, hashing, defaults, and constant property values.

## Important APIs/Data Structures
`PropConstraint` extends `Constraint` for property constraints and exposes interface type. `Property` stores summary, description, storage type, interface type, conversion templates, parser/printer hooks, bytecode hooks, hash expression, default value, and storage override. `NamedProperty` pairs a name with a property. `ConstantProp` exposes a constant interface-type value expression.

## Control Flow
Codegen builds `Property` wrappers from TableGen records or hardcoded constructor fields, then asks for hook snippets while generating op storage, accessors, parsing, printing, bytecode serialization, hashing, and verification.

## Dependencies
Depends on `Constraint`, LLVM `StringRef`, TableGen `Record`/`DefInit`, and forward declarations for dialect/type/predicate wrappers. The implementation depends on ODS property schema field names.

## Integration Points
Integrated into ODS op generation, declarative patterns using property constraints, op assembly format, bytecode support, and generated hash/equality for property storage.

## Risks
Most fields are raw snippets, making schema mistakes or invalid hook code appear as downstream compile or runtime parse failures. Divergence between storage type defaults and interface type defaults can create subtle behavior changes.

## Test/Build Signals
Signals include ODS generation for ops with properties, parser/printer round trips, bytecode read/write tests, verifier tests for property predicates, and generated code compilation for custom property hooks.
