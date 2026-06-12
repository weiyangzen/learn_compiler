# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/IR/FuncOps.h

## Purpose
Declares the public C++ API for Func dialect operations and dialect class.

## Important APIs/Data Structures
Generated operation declarations are included through `FuncOps.h.inc`, and the dialect declaration through `FuncOpsDialect.h.inc`. The header also provides LLVM dense-map info support for `mlir::func::FuncOp` later in the file.

## Control Flow
No local operation algorithms are implemented here; the header arranges dependencies for generated classes and exposes them to clients.

## Dependencies
Depends on bytecode, builders, builtin types, dialect support, op implementation, symbol tables, call/control-flow/function/infer-type/side-effect interfaces, and generated includes.

## Integration Points
Used throughout MLIR for `func.func`, `func.call`, `func.call_indirect`, `func.constant`, and `func.return` construction, matching, conversion, and analysis.

## Risks
Generated class APIs must match custom method implementations. Func is widely used, so signature or include-order changes have large blast radius.

## Test/Build Signals
Build signals include compilation of the many MLIR users of Func ops. Tests for parsing, symbols, calls, returns, function interfaces, and inlining exercise this header.
