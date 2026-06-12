# Research: sources/llvm-project/mlir/lib/Dialect/SMT/IR/SMTTypes.cpp

## Purpose

`SMTTypes.cpp` registers and verifies SMT dialect types. It defines helper predicates for SMT value types and implements custom parsing/printing helpers for function domains.

## Important APIs/data structures

- `SMTDialect::registerTypes()` registers generated SMT type definitions.
- `smt::isAnySMTValueType()` recognizes `BoolType`, `BitVectorType`, `ArrayType`, `IntType`, `SortType`, and `SMTFuncType`.
- `smt::isAnyNonFuncSMTValueType()` excludes `SMTFuncType` from the value-type set.
- `BitVectorType::verify()` enforces positive width.
- `ArrayType::verify()` requires SMT value domain and range types.
- `SMTFuncType::verify()` requires non-function SMT domain and range types.
- `SortType::verify()` requires non-function SMT sort parameters.

## Control Flow

Generated type classes are included, then dialect registration exposes them to the context. Type verifiers run during checked construction or parsing and reject invalid widths or invalid nested type categories. The domain parser/printer handles parenthesized comma-separated type lists for function-like type assembly.

## Dependencies

The file depends on SMT type and dialect headers, MLIR builders, dialect implementation utilities, and LLVM `TypeSwitch`/range helpers through the generated type code.

## Integration Points

These types are used by SMT ops, attributes, quantifier verifiers, and constant materialization. The helper predicates are shared policy functions used to keep operation and type verification consistent.

## Risks

The distinction between SMT value types and non-function SMT value types matters for quantifiers, arrays, functions, and sorts. Accidentally allowing function types in bound variables or sort parameters can create recursive higher-order shapes outside the intended dialect model.

## Test/build signals

Tests should parse and reject zero-width bit-vectors, invalid array domain/range types, function types with function-valued arguments or results, and sort parameters with function types. Build signal is successful compilation with generated `SMTTypes.cpp.inc`.
