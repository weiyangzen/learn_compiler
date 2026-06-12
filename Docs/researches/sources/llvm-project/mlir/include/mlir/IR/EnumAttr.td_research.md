# Research: sources/llvm-project/mlir/include/mlir/IR/EnumAttr.td

## Purpose
`EnumAttr.td` defines MLIR TableGen support for enum-like values used as attributes, properties, and generated C++ enum classes. It covers integer enums, bitmask enums, legacy enum-attribute forms, modern `EnumAttr` wrappers, enum-backed properties, named enum properties, and constraints for matching specific enum cases. The file is a central ODS vocabulary layer for dialect authors who need stable textual parsing/printing, verification, bytecode conversion, and C++ helper generation for enum values.

## Important APIs/Data Structures
- `EnumCase` is the base record for one enum case, carrying a C++ symbol, integer value, printed string, and storage width.
- `I8EnumCase`, `I16EnumCase`, `I32EnumCase`, and `I64EnumCase` define normal integer enum cases; `I*BitEnumCase`, `I*BitEnumCaseNone`, `I*BitEnumCaseBit`, and `I*BitEnumAttrCaseGroup` support bitmask cases and aliases.
- `EnumInfo` describes generated enum metadata: class name, namespace, C++ type, enumerants, bitwidth, underlying type, and utility function names such as `symbolize*`, `stringify*`, and `getMaxEnumValFor*`.
- `EnumAttrInfo` extends `EnumInfo` into an attribute-compatible form and controls whether a specialized attribute class is generated.
- `IntEnum`, `I*Enum`, `IntEnumAttr`, and `I*EnumAttr` model scalar integer enums and integer-backed enum attributes.
- `BitEnum`, `I*BitEnum`, `BitEnumAttr`, and `I*BitEnumAttr` model integer-backed bitmask enums and attribute forms with valid-bit predicates.
- `EnumParameter`, `EnumAttr`, `EnumProp`, `EnumPropWithAttrForm`, `NamedEnumProp`, and `NamedEnumPropWithAttrForm` bridge enums into attribute parameters and operation properties.
- `ConstantEnumCase`, `EnumAttrIsOneOf`, and `EnumAttrIsNoneOf` provide reusable constraints for declarative patterns and ODS verification.

## Control Flow
TableGen records are composed by inheritance. Dialect definitions first declare enum cases, group them into an `EnumInfo`-derived record, then either use that record directly for properties or wrap it in `EnumAttr` for an attribute definition. Parser/printer snippets are generated from `parameterParser` and `parameterPrinter`: scalar enum parsing reads one keyword/string and calls the generated string-to-symbol helper; bit enum parsing loops over separator-delimited symbols and ORs the flags. Property conversion snippets translate enum storage to and from `IntegerAttr`, MLIR bytecode varints, and optional textual parser forms. Constraint records expand into `CPred` expressions that generated verifiers and pattern code use at compile time.

## Dependencies
This file includes `mlir/IR/AttrTypeBase.td` and `mlir/IR/Properties.td`. It depends on ODS concepts such as `AttrDef`, `AttrParameter`, `Property`, `DefaultValuedAttr`, `ConstantAttr`, `ConfinedAttr`, `CPred`, and predicate combinators. Generated C++ snippets reference MLIR parser/printer APIs, `IntegerAttr`, `IntegerType`, `FieldParser`, `FailureOr`, `LogicalResult`, LLVM `StringRef`, `std::optional`, and bytecode reader/writer hooks.

## Integration Points
`EnumAttr.td` feeds MLIR TableGen backends that emit enum declarations, stringify/symbolize utilities, attribute classes, property conversion code, parser/printer hooks, bytecode serialization, and constraints. Dialects use these definitions in op arguments, attr/type parameters, op properties, declarative assembly formats, and rewrite patterns. The generated enum helpers are also used by hand-written C++ code when constructing or inspecting MLIR attributes and properties.

## Risks
The older `*EnumAttrCase` forms coexist with newer `EnumCase` forms, so new definitions can accidentally mix legacy and modern patterns. Bit enum separators are restricted to `|` or `,`; other separators fail an assertion. Bit positions are range-checked in TableGen, but grouped aliases can obscure the exact set of valid bits if declarations are poorly organized. Property conversion from raw integer attributes casts directly to the enum type, so correctness relies on the generated predicate/verifier being invoked. Specialized attribute generation changes storage and return types, which can break downstream assumptions if toggled after API users exist.

## Test/Build Signals
Build failures usually surface during TableGen generation if cases, widths, separators, or attribute/property records are malformed. C++ compile failures indicate mismatched generated helper names, namespaces, or missing includes for generated enum users. MLIR parser/printer tests should cover scalar enum spelling, bit enum combinations, invalid symbols, and generic/custom attr forms. Bytecode round-trip tests are relevant for `EnumProp` users. Pattern tests should cover `ConstantEnumCase`, `EnumAttrIsOneOf`, and `EnumAttrIsNoneOf` constraints.
