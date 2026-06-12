# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/CodegenUtils.h

## Purpose
This header declares reusable MLIR code-generation utilities for SparseTensor transforms. It exposes runtime encoding helpers, function-call generation helpers, buffer/tensor allocation helpers, sparse constant iteration, reshape math helpers, and small inline constant builders.

## Important APIs/data structures
Important declarations include `EmitCInterface`, `FuncCallOrInlineGenerator`, overhead/primary type encoding and suffix functions, `genCast`, `genScalarToTensor`, `genIndexLoad`, `getOneAttr`, `genIsNonzero`, reshape helpers, `getFunc`, `createFuncCall`, opaque pointer type helpers, alloca/allocation helpers, `sizesFromSrc`, `getTop`, `foreachInSparseConstant`, `loadAll`, `storeAll`, `genToMemref`, slice offset/stride helpers, `genReader`, and `genMapBuffers`.

Inline helpers generate zero/one/index/integer/action/type-encoding constants, materialize values from attributes, and identify scalar or zero-rank tensor types.

## Control Flow
The declarations support both direct inline code generation and helper-function outlining. `FuncCallOrInlineGenerator` uses CRTP: callers provide a mangled function name and implementation generator, while the base either emits implementation inline or creates/reuses a private `func.func` and emits a call. Other APIs are direct builder helpers that emit dialect operations at the caller's insertion point.

## Dependencies
The header includes arith, complex, func, LLVM, SparseTensor IR/enums/type helpers, reshape utilities, and MLIR builders. It forward declares common MLIR classes and lives in `mlir::sparse_tensor`.

## Integration Points
This is a common utility header for SparseTensor transform and conversion files. It bridges sparse lowering to MLIR dialect construction and to runtime-library ABI declarations. Its constants and type encodings must stay consistent with SparseTensor runtime enums and generated SparseTensor IR definitions.

## Risks
Many helpers assume validated inputs and may assert or reach unreachable code for unsupported types. `FuncCallOrInlineGenerator` inserts outlined functions near the enclosing `func.func`, so it requires a normal module/function context. Inline constant helpers support complex, scalar, tensor, and vector types but not arbitrary attributes.

## Test/build signals
Build signals are broad because this header is included by many SparseTensor transform files. Tests should exercise outlined helper generation, runtime C-interface attributes, type encoding constants, scalar-to-tensor conversions, dynamic allocations, sparse constant callbacks, reader/map buffer setup, and slice folding.
