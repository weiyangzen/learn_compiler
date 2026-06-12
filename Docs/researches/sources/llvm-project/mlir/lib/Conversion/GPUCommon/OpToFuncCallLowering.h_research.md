# Research: sources/llvm-project/mlir/lib/Conversion/GPUCommon/OpToFuncCallLowering.h

## Purpose
This header declares a generic conversion pattern that lowers scalar math-like GPU/device operations to external LLVM function calls, with type-specific function selection and optional fast-math approximate functions.

## Important APIs/data structures
The main template is `OpToFuncCallLowering<SourceOp>`, a `ConvertOpToLLVMPattern`. Constructor parameters provide function names for f32, f64, approximate f32, f16, and optional i32 cases. Helper methods include `maybeCast`, `getFunctionType`, `appendOrGetFuncOp`, and `getFunctionName`.

## Control flow
The pattern asserts a single result, verifies the op is inside a function-like region, casts f16/bf16 operands to f32 when no direct f16 function is available, chooses an ABI result type, constructs an LLVM function type, selects a function name based on operand type and fast-math flags, inserts or reuses an `llvm.func`, emits `llvm.call`, and replaces the original op. Boolean results are represented as i32 at ABI level and converted back by comparing the call result with zero; widened half/bfloat results are truncated back to the original type.

## Dependencies
The header depends on LLVM common patterns, Arith fast math attributes, GPU dialect, LLVM dialect, builders, symbol lookup, and function interfaces.

## Integration points
NVVM math/libdevice lowering can instantiate this template for math operations and map them to target library symbols such as NVVM libdevice functions. It centralizes symbol insertion and fast-math selection so per-op conversion code only provides function names.

## Risks
The pattern only supports single-result operations and assumes either same operand/result type or boolean result behavior. It only recognizes f16, bf16, f32, f64, and i32 function mappings. Function declarations are inserted near the parent function with a sanitized global location, so symbol visibility/linkage policy is minimal. Boolean ABI semantics rely on nonzero meaning true.

## Test/build signals
Tests should instantiate the template through a target lowering and cover f32/f64/f16/bf16 casts, approximate f32 selection under `afn` or `fast`, i32 functions, boolean result conversion, symbol reuse, and failure when no function name is available.
