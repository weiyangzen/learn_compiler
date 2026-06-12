# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/TestOpsSyntax.td

## Purpose

This TableGen file defines a syntax-focused subset of MLIR `test` dialect operations. Its main purpose is to exercise declarative assembly format generation, custom directives, optional groups, oilists, regions, successors, type inference in formats, properties, attributes, and parser/printer edge cases.

Unlike `TestOps.td`, this file concentrates on textual syntax behavior and the generated hooks used by `TestOpsSyntax.cpp`.

## Important APIs/Data Structures

- `class TEST_Op<string mnemonic, list<Trait> traits = []>` is the local operation base bound to `Test_Dialect`.
- Custom assembly operations include `WrappingRegionOp`, `PrettyPrintedRegionOp`, and `PolyForOp` with `hasCustomAssemblyFormat = 1`.
- Declarative assembly format features include literals, `attr-dict`, `attr-dict-with-keyword`, `prop-dict`, `operands`, `regions`, `type(...)`, `functional-type(...)`, `qualified(...)`, optional groups, else groups, oilists, and custom directives.
- Operand/result structures cover required, optional, variadic, variadic-of-variadic, multiple variadic groups, buildable types, non-buildable types, and segment-size traits.
- Region and successor structures cover required regions, variadic regions, implicit terminator regions, and variadic successors.
- Attribute/property structures include unit attributes, unit properties, optional/default enum attributes, enum properties, compound attributes, nested attributes, nested types, optional properties, and default-valued properties.
- Type inference definitions use `AllTypesMatch`, `TypesMatchWith`, `RangedTypesMatchWith`, `OptionalTypesMatchWith`, and `InferTypeOpInterface`.

## Control Flow

The file progresses from custom syntax operations to increasingly detailed assembly-format cases:

1. Custom parser/printer operations define region wrapping, pretty-region parsing, polyfor region arguments, optional locations, and custom operation-name parsing.
2. Oilist operations test keyword-only clauses, unit properties, optional operands, variadic operands, custom directives inside oilists, and allowed literals.
3. General format operations test literal tokens, elided attributes, optional attributes, symbol attributes, buildable types, regions, results, operands, successors, variadics, and optional operands/results.
4. Property and attribute format cases test optional/default values, enum disambiguation, prop-dict behavior, compound and nested attributes/types, and qualified printing.
5. Custom directive operations map declarative `custom<...>` directives to C++ parse/print helpers in `TestOpsSyntax.cpp`.
6. Type-matching and inference operations test when generated parsers can infer result types from operands, attributes, regions, and `InferTypeOpInterface`.

The generated parser/printer code is emitted from the `assemblyFormat` strings. Operations with `hasCustomAssemblyFormat = 1` rely on handwritten methods in `TestOpsSyntax.cpp`.

## Dependencies

- Local TableGen includes: `TestAttrDefs.td`, `TestDialect.td`, and `TestTypeDefs.td`.
- MLIR TableGen includes: `mlir/IR/OpBase.td` and `mlir/Interfaces/InferTypeOpInterface.td`.
- C++ implementations in `TestOpsSyntax.cpp` provide custom directives such as `CustomOptionalOperand`, `CustomDirectiveOperands`, `CustomDirectiveResults`, `CustomDirectiveRegions`, `CustomDirectiveSuccessors`, `CustomDirectiveAttributes`, `CustomDirectiveSpacing`, `CustomDirectiveAttrDict`, `CustomDirectiveOptionalOperandRef`, `OptionalLoc`, and `CustomOperationNameEntry`.
- The generated headers and source fragments are included by `TestOpsSyntax.h` and `TestOpsSyntax.cpp`.

## Integration Points

- Produces `TestOpsSyntax.h.inc` operation class declarations and `TestOpsSyntax.cpp.inc` generated parsers/printers/op lists.
- The generated op list is registered by `TestDialect::registerOpsSyntax()` in `TestOpsSyntax.cpp`.
- Uses types and attributes from the broader test dialect definitions, especially compound/nested attrs and test-specific optional-value types.
- Shares `TestReturnOp` expectations with the broader operation set for implicit terminator and region-wrapper tests.
- Provides named operations used by MLIR parser/printer and assembly-format lit tests.

## Risks

- Declarative assembly format strings are highly sensitive to anchor placement, optional-group syntax, segment-size traits, and whether a type is buildable.
- Custom directive declarations must match exact C++ function signatures generated from operand, type, region, successor, attribute, and `ref(...)` arguments.
- Multiple variadic operands/results require correct `AttrSizedOperandSegments`, `AttrSizedResultSegments`, or segment attribute definitions.
- Type inference tests can fail if result types are not inferable from the chosen format or if `InferTypeOpInterface` implementations change signatures.
- Adjacent optional enum/default-property formats depend on constrained keyword parsing; adding enum cases or changing spellings may introduce ambiguity.
- The file intentionally tests edge cases such as operation names containing dots and empty/optional type syntax, so simplification can silently remove parser coverage.

## Test and Build Signals

- TableGen generation of `TestOpsSyntax.h.inc` and `TestOpsSyntax.cpp.inc` is the first build signal.
- C++ compilation of `TestOpsSyntax.cpp` confirms that generated custom directive calls match the handwritten helpers.
- Parser/printer round-trip lit tests over the `test.*` syntax ops are the primary behavioral signal.
- Focused failures usually point to the specific format feature under test: oilist parsing, optional anchors, attr/property elision, segment sizes, custom directives, region/successor printing, or inferred result type generation.
