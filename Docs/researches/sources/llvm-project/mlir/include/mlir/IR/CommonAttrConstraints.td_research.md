# Research: sources/llvm-project/mlir/include/mlir/IR/CommonAttrConstraints.td

## Purpose
`CommonAttrConstraints.td` defines reusable ODS/TableGen constraints for MLIR attributes. Dialect operation definitions use these records to declare attribute kinds, optional/default behavior, element typing, constants, and value restrictions.

## Important APIs/Data Structures
- `Attr` is the base attribute constraint and carries predicate, summary, storage type, return type, builder conversion, default value, and optionality metadata.
- `DialectAttr` specializes attributes that belong to a specific dialect.
- Modifiers include `DefaultValuedAttr`, `DefaultValuedOptionalAttr`, `OptionalAttr`, `DefaultValuedStrAttr`, and `DefaultValuedOptionalStrAttr`.
- Primitive constraints include `AnyAttr`, `LocationAttr`, `BoolAttr`, `IndexAttr`, fixed-width integer attrs, `APIntAttr`, float attrs, string attrs, `TypeAttr`, and `UnitAttr`.
- Composite constraints cover `DictionaryAttr`, `ElementsAttr`, dense arrays, integer/float elements attributes, ranked elements attributes, affine map attrs, integer set attrs, arrays, and symbol reference attrs.
- Derived/constant records include `DerivedAttr`, `DerivedTypeAttr`, `ConstantAttr`, `ConstF32Attr`, `ConstBoolAttrFalse`, `ConstBoolAttrTrue`, `ConstUnitAttr`, and `ConstantStrAttr`.
- Refinement constraints include `ConfinedAttr`, `AllAttrOf`, integer range/value constraints, array count constraints, dense array positivity/sortedness constraints, nth-element checks, and `IsNullAttr`.

## Control Flow
The file builds attribute constraints by composing `CPred`, `And`, and other predicate structures from `Constraints.td`. ODS generators consume the resulting records to emit verifier checks, accessors, default-value behavior, and pattern-matching code. `ConfinedAttr` is the main composition path: it preserves the base attribute access/storage metadata while conjoining additional predicates.

## Dependencies
- Includes `Constraints.td`, `CommonTypeConstraints.td`, and `DialectBase.td`.
- C++ predicate snippets reference MLIR attribute classes such as `BoolAttr`, `IntegerAttr`, `FloatAttr`, `StringAttr`, `TypeAttr`, `UnitAttr`, `ElementsAttr`, `DenseArrayAttr`, `ArrayAttr`, `SymbolRefAttr`, and `FlatSymbolRefAttr`.
- Some records depend on type constraints from `CommonTypeConstraints.td`, for example typed attributes and type attributes.

## Integration Points
- Operation definitions use these records in attribute lists to generate typed accessor APIs and verifier diagnostics.
- Pattern definitions can use constant and confined attributes to match more specific IR.
- Generated constraint declarations/definitions are used by C++ verification helpers.
- Symbol and affine-related constraints connect attribute verification with symbol tables, affine maps, and integer sets.

## Risks
- Predicates often use `cast` after a base attribute kind is assumed; using refinement constraints without the correct base kind can produce invalid generated code or assertions.
- Default values are explicitly described as unvalidated in several modifiers, so defaults can bypass constraints unless surrounding verifiers account for them.
- `UnitAttr` has special optional semantics; treating it like a normal required attribute can change generated accessor behavior.
- Dense array constraints are type-specific and depend on the correct dense attribute wrapper record being passed.
- Changing summaries affects verifier error messages and generated documentation.

## Test/Build Signals
- TableGen generation of op definitions and attribute constraint helpers exercises the records.
- C++ compilation of generated op classes catches invalid accessor/storage metadata and malformed predicates.
- Dialect verifier tests that check attribute type, default, optional, constant, array-size, and integer-range diagnostics validate behavior.
