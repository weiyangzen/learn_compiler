# Research: sources/llvm-project/mlir/lib/Conversion/MathToNVVM/MathToNVVM.cpp

## Purpose
This file lowers Math dialect and selected Arith floating-point operations to CUDA libdevice calls suitable for NVVM pipelines. It also has a custom lowering for `math.sincos`.

## Important APIs/data structures
`populateOpPatterns`, `populateIntOpPatterns`, and `populateFloatIntOpPatterns` register `ScalarizeVectorOpLowering` plus `OpToFuncCallLowering` for libdevice function names. `SincosOpLowering` allocates temporary LLVM stack slots and calls `__nv_sincos*` or `__nv_fast_sincosf`. `populateLibDeviceConversionPatterns` is the public pattern population API.

## Control flow
The pass builds a data-layout-aware `LLVMTypeConverter`, populates libdevice patterns, and configures a target where Builtin, Func, Vector, LLVM, and NVVM dialects are legal. It marks selected LLVM math ops illegal so earlier generic math-to-LLVM intrinsics can be rewritten to libdevice calls. `SincosOpLowering` extends f16/bf16 to f32, allocates sin/cos result pointers in the nearest automatic allocation scope, emits a runtime call, loads results, and truncates back if needed.

## Dependencies
The implementation depends on Arith, Func, LLVM dialect, NVVM dialect, Math, Vector, Builtin, Pass, GPUCommon lowering helpers, and `OpToFuncCallLowering`.

## Integration points
This conversion plugs into CUDA GPU lowering pipelines after or alongside LLVM type conversion. Fast-math `afn` flags select approximate f32 libdevice variants for supported operations. Runtime integration is through emitted declarations/calls to CUDA libdevice symbols such as `__nv_expf`, `__nv_fast_sinf`, and `__nv_pow`.

## Risks
Correctness depends on libdevice availability and symbol naming. The custom `sincos` lowering asserts that an automatic allocation scope exists and inserts declarations near the parent function, so unusual IR nesting can fail. f16/bf16 `sincos` computes in f32, which may be intended but is not exact half precision. The target only marks a subset of LLVM math ops illegal, so some generic intrinsics may remain unless covered by patterns or prior pipeline choices.

## Test/build signals
Tests should cover normal and approximate f32 names, f64 names, f16 handling where provided, vector scalarization, `sincos` temporary allocation placement, and conversion of selected Arith ops like `remf`, `maxnumf`, and `minnumf`. Build success requires GPUCommon helper linkage and NVVM dialect availability.
