# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/IR/Async.h

## Purpose
Provides the public C++ header for the Async dialect, its generated operations, and small helper utilities.

## Important APIs/Data Structures
Includes generated `AsyncOpsDialect.h.inc` and `AsyncOps.h.inc`. Defines `async::isRefCounted(Type)` for `TokenType`, `ValueType`, and `GroupType`, and LLVM `PointerLikeTypeTraits` for `async::FuncOp`.

## Control Flow
Clients include this header to parse, create, pattern-match, or transform async operations. Generated classes come from `AsyncOps.td`; helper code supports runtime reference-counting passes and pointer-dense containers.

## Dependencies
It depends on async types, MLIR bytecode, builders, symbol tables, call/control-flow/function/infer-type/side-effect interfaces, and generated Async dialect includes.

## Integration Points
This is the central include for async IR consumers, async-to-runtime conversions, reference-counting passes, and dialect registration.

## Risks
`isRefCounted` must match the runtime lowering model. The pointer-like trait assumes available low bits on `FuncOp` opaque pointers, which must remain valid for LLVM dense data structures.

## Test/Build Signals
Compilation of async dialect users validates generated includes. Tests for async ref counting, runtime conversion, and async function/call parsing exercise this header.
