# Research: sources/llvm-project/mlir/lib/Conversion/GPUCommon/GPUOpsLowering.h

## Purpose
This header declares reusable GPU lowering utilities and conversion patterns shared by GPU-to-NVVM, GPU-to-LLVM-SPV, and GPU runtime lowering.

## Important APIs/data structures
Top-level helpers are `getOrDefineFunction` and `getOrCreateStringConstant`. Pattern/data declarations include `GPUDynamicSharedMemoryOpLowering`, `GPUFuncOpLoweringOptions`, `GPUFuncOpLowering`, `GPUPrintfOpToHIPLowering`, `GPUPrintfOpToLLVMCallLowering`, `GPUPrintfOpToVPrintfLowering`, `GPUReturnOpLowering`, `impl::scalarizeVectorOp`, and `ScalarizeVectorOpLowering`.

`GPUFuncOpLoweringOptions` captures target-specific function lowering policy: private alloca address space, workgroup memory address space, optional kernel/block-size/cluster-size attribute names, kernel and non-kernel calling conventions, and workgroup attribution encoding mode.

## Control flow
The header does not implement most algorithms, but its pattern declarations define the conversion entry points invoked by dialect conversion. Template `ScalarizeVectorOpLowering` forwards matched ops and adaptor operands to `impl::scalarizeVectorOp`, allowing target code to reuse element-wise lowering for vector-shaped operations.

## Dependencies
The header depends on LLVM common pattern utilities, GPU dialect ops, LLVM dialect ops/attributes, and function discardable attribute lowering. It exposes only the knobs needed by target-specific conversion files.

## Integration points
NVVM supplies NVVM address spaces and kernel attributes to `GPUFuncOpLoweringOptions`; LLVM-SPV supplies OpenCL/SPIR calling conventions and workgroup argument encoding. Printf patterns are selected by target-specific passes depending on runtime ABI requirements.

## Risks
Because this header is shared, option semantics must remain broad enough for all targets. Incorrect address space or calling convention options produce valid-looking LLVM dialect IR with wrong backend semantics. Template scalarization assumes the source op is compatible with recreating scalar ops by operation name and attributes.

## Test/build signals
Compilation of downstream target libraries exercises the declarations. Behavioral coverage should be driven through target-specific lowering tests that instantiate each pattern with concrete address spaces, calling conventions, and printf ABI settings.
