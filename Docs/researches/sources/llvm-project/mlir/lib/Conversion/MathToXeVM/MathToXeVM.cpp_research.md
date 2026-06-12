# Research: sources/llvm-project/mlir/lib/Conversion/MathToXeVM/MathToXeVM.cpp

## Purpose
This file rewrites selected Math operations, and optionally `arith.divf`, to calls to SPIR-V OpenCL native math functions for XeVM-oriented pipelines. It only converts operations marked with fast approximate math (`afn`).

## Important APIs/data structures
`ConvertNativeFuncPattern<Op>` is the reusable conversion pattern. It validates SPIR-V-compatible scalar/vector float types, checks the `afn` fast-math flag, mangles native function names, creates or reuses LLVM function declarations with `LLVM::lookupOrCreateFn`, and emits `LLVM::CallOp`. `populateMathToXeVMConversionPatterns` registers native exp, cos, exp2, log, log2, log10, powr, rsqrt, sin, sqrt, tan, and optional native divide conversions.

## Control flow
The pass populates patterns according to the `convertArith` option, marks Builtin and LLVM dialects legal, and applies partial conversion. A matching op is replaced only when its result and operands are floats or rank-1 vectors with SPIR-V-allowed sizes 2, 3, 4, 8, or 16. The call receives converted LLVM fast-math attributes so later LLVM optimizations can preserve approximate semantics.

## Dependencies
The implementation depends on Arith fast-math attr conversion, LLVM function call utilities, LLVM dialect, Math dialect, Builtin dialect, Pass infrastructure, and `formatv` for match diagnostics.

## Integration points
The emitted functions use mangled names such as native OpenCL SPIR-V helper symbols and are inserted into the nearest symbol table. The conversion is intended to compose with XeVM/GPU lowering pipelines where approximate native math is acceptable and downstream runtime/device libraries resolve the declarations.

## Risks
Ops without the `afn` flag are intentionally left unchanged. Unsupported vector sizes and matrix-like vectors fail matching. The name mangling is local and must remain compatible with the runtime's expected native function ABI. Partial conversion with only Builtin/LLVM legal means unconverted source ops may remain if they are not illegal in the target.

## Test/build signals
Tests should cover `afn` gating, scalar f16/f32/f64 mangling, vector sizes including 3 and rejection of unsupported sizes, optional arith divide conversion, and LLVM fast-math attr preservation on calls. Build success requires LLVM call utility and Arith attr conversion symbols.
