# Research: sources/llvm-project/mlir/lib/Conversion/MathToXeVM/CMakeLists.txt

## Purpose
This CMake file builds the `MLIRMathToXeVM` conversion library for lowering selected fast Math operations to XeVM/OpenCL native function calls.

## Important APIs/data structures
The target is declared with `add_mlir_conversion_library`, compiles `MathToXeVM.cpp`, exports the MathToXeVM include directory, and depends on `MLIRConversionPassIncGen`.

## Control flow
CMake links LLVM `Core` and publishes dependencies for Arith attribute conversion, Arith dialect ops, LLVM common conversion, LLVM dialect/function call utilities, Math dialect, XeVM dialect, pass infrastructure, and transforms.

## Dependencies
Key dependencies include `MLIRArithAttrToLLVMConversion`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, `MLIRMathDialect`, and `MLIRXeVMDialect`. These match the source's conversion of fast-math attributes and emission of LLVM calls to mangled native functions.

## Integration points
The target supports Xe GPU lowering pipelines that need native OpenCL math intrinsics represented as LLVM calls.

## Risks
The implementation mostly emits LLVM dialect calls rather than XeVM ops directly, so `MLIRXeVMDialect` may be present for broader pipeline integration rather than a direct op dependency in the source. Final linking must provide the mangled native functions.

## Test/build signals
Build success should confirm generated pass definitions and LLVM function-call utilities are available. Conversion tests should link this target and verify native function declaration/call emission.
