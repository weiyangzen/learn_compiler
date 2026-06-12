# Research: sources/llvm-project/mlir/lib/Dialect/PDL/IR/PDLTypes.cpp

## Purpose

This file implements PDL dialect type registration and handwritten behavior for PDL range types. It bridges generated type definitions with custom parsing, printing, classification, and verification logic.

## Important APIs and data structures

- Generated type method definitions are included through `PDLOpsTypes.cpp.inc`.
- `PDLDialect::registerTypes()` registers all generated PDL types.
- `parsePDLType()` delegates to the generated type parser and emits an invalid PDL type diagnostic on failure.
- `PDLType::classof(Type type)` classifies any type owned by the PDL dialect as a PDL type.
- `pdl::getRangeElementTypeOrSelf(Type type)` unwraps `RangeType` to its element type.
- `RangeType::parse`, `RangeType::print`, and `RangeType::verify` implement the `!pdl.range<...>` element-type behavior.

## Control flow

Type registration is invoked from `PDLDialect::initialize()` in `PDL.cpp`. When parsing a range type, `RangeType::parse()` parses `<element>`, delegates the element to `parsePDLType()`, rejects nested ranges, and returns `RangeType::get(elementType)`. Printing emits the generated spelling of the element type between angle brackets. Verification ensures the element is one of the accepted non-range PDL types.

## Dependencies

The implementation depends on PDL dialect/type headers, MLIR builders and dialect implementation support, generated PDL type definitions, and LLVM type casting utilities.

## Integration points

PDL operations use range types for variadic operands, values, types, attributes, and operation collections. `getRangeElementTypeOrSelf()` is used by operation verification in `PDL.cpp`, especially `RangeOp::verify()`, to compare scalar and range element types uniformly.

## Risks

- `parsePDLType()` notes a known double-error risk when a generated type parser recognizes a keyword but the specific type parser emits its own error.
- Nested ranges are rejected both in parsing and verification; any future design allowing nested collections would need changes here.
- `PDLType::classof` treats all types in the dialect as PDL types, so adding non-pattern helper types to the dialect would affect range verification.

## Test/build signals

Tests should parse and print all PDL scalar types and valid range types, reject nested ranges, reject non-PDL range elements, and verify diagnostics for malformed type spellings. Build coverage comes from `MLIRPDLDialect` and generated `MLIRPDLOpsIncGen`.
