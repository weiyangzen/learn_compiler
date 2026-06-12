# Research: sources/llvm-project/mlir/include/mlir/IR/Properties.td

## Purpose

`Properties.td` defines TableGen classes for MLIR operation properties. Properties are structured C++ fields associated with operations and can be parsed, printed, converted to/from attributes, serialized to bytecode, hashed, defaulted, constrained, and composed.

## Important APIs/Data Structures

- `class Property<storageTypeParam, desc, interfaceTypeParam>` is the base property definition and extends `PropConstraint`.
- Core property fields include `storageType`, `interfaceType`, `convertFromStorage`, `assignToStorage`, `convertToAttribute`, `convertFromAttribute`, `hashProperty`, `parser`, `optionalParser`, `printer`, bytecode read/write bodies, `baseProperty`, `defaultValue`, and `storageTypeValueOverride`.
- Bytecode helper `defvar`s provide attribute-based fallback serialization: `readMlirBytecodeUsingConvertFromAttribute` and `writeMlirBytecodeWithConvertToAttribute`.
- Primitive properties include `IntProp`, `I32Prop`, `I64Prop`, `StringProp`, `BoolProp`, and `UnitProp`, with deprecated `*Property` aliases.
- `DefaultValuedProp` adds default values.
- `ConfinedProp` combines a property with an additional predicate.
- `ConstantProp` creates constant-valued property constraints.
- `ArrayProp` stores arrays as `SmallVector` and interfaces as `ArrayRef`.
- `IntArrayProp` specializes array attribute conversion for integer arrays.
- `OptionalProp` stores optional property values and supports `none`/`some<...>` or delegated syntax.

## Control Flow

ODS consumes these TableGen definitions when generating operation property structs and accessors. The generated code uses `assignToStorage` when builders set properties, `convertFromStorage` when getters expose interface values, parser/printer bodies for custom assembly formats, and attribute conversion for generic syntax or compatibility paths.

For bytecode, primitive properties implement direct compact encodings where possible. Composite properties such as arrays and optionals recursively invoke element/property bytecode hooks. The attribute-based bytecode fallback can be opted into but is explicitly less optimal.

Predicate composition flows through `PropConstraint`. `ConfinedProp` ANDs predicates, `ArrayProp` applies the element predicate to every exposed element, and `OptionalProp` accepts absence or applies the underlying predicate to the present value.

## Dependencies

The file includes `mlir/IR/Constraints.td` and `mlir/IR/Utils.td`. Generated code references MLIR parser/printer APIs, attributes such as `ArrayAttr`, `BoolAttr`, and `UnitAttr`, bytecode reader/writer APIs, LLVM helpers such as `all_of`, `interleaveComma`, `map_range`, `hash_value`, and C++ storage types including `std::string`, `std::optional`, and `SmallVector`.

## Integration Points

- Operation definitions use these property classes in ODS.
- Generated operation code integrates with `OperationSupport.h` property hooks through property initialization, default population, conversion, comparison, and hashing.
- Assembly formats use `parser`, `optionalParser`, and `printer` bodies.
- Bytecode dialect serialization uses `readFromMlirBytecode` and `writeToMlirBytecode`.
- DRR/property constraints can use `ConstantProp` and inherited `PropConstraint` behavior.

## Risks

- The generated snippets are code strings; substitution mistakes become generated C++ compile failures.
- Storage and interface types may differ, so `convertFromStorage` and `assignToStorage` must be consistent.
- Defaults must be valid for storage initialization and comparable for elision.
- `OptionalProp` delegated parsing is only valid with a `std::nullopt` default and an underlying optional parser.
- Attribute-based bytecode fallback is less efficient and can obscure encoding expectations.
- `UnitProp` supports both true and false syntax, which differs from ordinary `UnitAttr` presence-only intuition.

## Test/Build Signals

This TableGen file is guarded by `PROPERTIES`. Build coverage should include TableGen generation and compilation of property-bearing operations. Tests should exercise primitive properties, defaults, confined predicates, constant matching, arrays, integer arrays, optionals with delegated and general syntax, generic attribute conversion, custom assembly parsing/printing, bytecode round trips, and property hashing/comparison.
