# Research: sources/llvm-project/mlir/lib/TableGen/Property.cpp

## Purpose
This file implements wrappers for MLIR operation properties and property constraints in TableGen. Properties are structured operation data distinct from attributes and operands, with interface types, storage defaults, converters, parsers, printers, and predicates.

## Important APIs/data structures
`PropConstraint` exposes `getInterfaceType()`. `Property` wraps either a concrete property record or a synthesized property derived from a record plus explicit summary/interface/convertor/storage fields. It exposes storage type, interface type, default value, convert-from-storage call, assign-to-storage call, convert-to-attribute call, parser/printer calls, optional storage type value override, summary, condition template, predicate, property def name, and base property. `ConstantProp` exposes a constant property value.

## Control Flow
Construction from a record reads string-like fields using `getValueAsString()` helper, which supports both `StringInit` and other initializer text. If the property has a `baseProperty`, construction recursively wraps that base and fills unset fields from it. `getPredicate()` returns the property's predicate record, and `getBaseProperty()` unwraps the base property def.

## Dependencies
The file depends on `mlir/TableGen/Property.h`, `Operator.h`, `Predicate.h`, and LLVM TableGen record/init APIs.

## Integration Points
`Operator.cpp` classifies operation arguments as `NamedProperty` when records derive from `Property`. `CodeGenHelpers.cpp` emits property verifier functions from property constraints. `Pattern.cpp` binds property matchers and constants in rewrite pattern DAGs.

## Risks
Base-property inheritance means unset fields can be implicitly filled, so schema changes may have wide generated-code effects. Generic property constraints without interface types are restricted elsewhere. String-valued generated snippets are not validated until emitted C++ is compiled.

## Test/build signals
Operation property TableGen tests, generated op verifier tests, and C++ compilation of generated property code are the main signals. Failures may show as missing converters/parsers or rejected pattern property bindings.
