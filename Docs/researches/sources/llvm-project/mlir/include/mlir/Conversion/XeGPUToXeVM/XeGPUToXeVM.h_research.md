# Research: sources/llvm-project/mlir/include/mlir/Conversion/XeGPUToXeVM/XeGPUToXeVM.h

## Purpose

`XeGPUToXeVM.h` declares the pass and pattern API for lowering XeGPU dialect operations to XeVM dialect operations.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_CONVERTXEGPUTOXEVMPASS`. The public API is `populateXeGPUToXeVMConversionPatterns(const LLVMTypeConverter &, RewritePatternSet &)`. Important structures include `LLVMTypeConverter`, `RewritePatternSet`, `DialectRegistry`, and `Pass`.

## Control Flow

Clients configure an LLVM type converter, populate XeGPU-to-XeVM patterns, and run conversion. `Passes.td` exposes a `use-64bit-index` option for index type conversion in the pass.

## Dependencies

Direct dependencies are `<memory>` and generated declarations. Semantic dependencies include XeGPU, XeVM, Vector, MemRef, Arith, LLVM, Index, GPU, SCF, and LLVM type conversion.

## Integration Points

This conversion is the bridge from high-level XeGPU operations to XeVM, usually after Vector-to-XeGPU and before XeVM-to-LLVM.

## Risks

Index-width selection affects ABI and address calculations. The pattern API takes an LLVM type converter even though the target is XeVM, so type-conversion consistency matters for the subsequent XeVM-to-LLVM step.

## Test and Build Signals

Build signals include generated pass declaration and pattern API linkage. Test signals include XeGPU operations lowering to XeVM with both 64-bit and non-64-bit index configurations.
