# Research: sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/IR/WasmSSATypes.td

## Purpose
This TableGen file defines WasmSSA type constraints, dialect-specific types, type attributes, and numeric attribute constraints.

## Important APIs/Data Structures
Type constraints include integer, floating-point, numeric, vector, reference, value, and result categories. Dialect types include `FuncRef`, `ExternRef`, `Limit`, `LocalRef`, and `Table`. `Limit` stores minimum and optional maximum bounds. `LocalRef` wraps a Wasm value type and has an inferred-context builder. `Table` combines a reference type and limit. Type attributes include function, limit, table, and value type attributes.

## Control Flow
There is no runtime control flow. TableGen emits type classes, parsers/printers, builders, and constraint functions such as `isWasmNumericType`, `isWasmRefType`, and `isWasmValueType`.

## Dependencies
The file includes `WasmSSABase.td`, attribute/type base definitions, built-in types, and common attribute/type constraints. It aliases `FunctionType` for Wasm function signatures.

## Integration Points
`WasmSSAOps.td` uses these constraints for operands, results, and attributes. `WasmSSA.h` includes the generated type classes and type constraint functions for C++ clients.

## Risks
WebAssembly value type coverage is encoded here; missing or overly broad constraints affect every op verifier. The `Limit` assembly format and optional maximum are compatibility-sensitive. `LocalRef` is central to function locals and must stay consistent with local get/set/tee verifiers.

## Test/Build Signals
Build should generate WasmSSA type definitions and type constraint includes. Tests should parse/print all dialect types, verify constraint helpers for numeric/reference/value types, and validate ops that use `LocalRef`, `Limit`, and `Table` attributes.
