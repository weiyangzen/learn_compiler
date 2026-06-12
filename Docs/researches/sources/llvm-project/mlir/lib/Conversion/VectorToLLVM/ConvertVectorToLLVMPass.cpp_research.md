# Research: sources/llvm-project/mlir/lib/Conversion/VectorToLLVM/ConvertVectorToLLVMPass.cpp

## Purpose

This file implements the full Vector-to-LLVM pass. It orchestrates progressive Vector-to-Vector lowering, optional architecture-specific vector lowering, final Vector-to-LLVM dialect conversion, and target legalization for ArmSVE and X86 export.

## Important APIs/data structures

- `GEN_PASS_DEF_CONVERTVECTORTOLLVMPASS`: imports the generated pass base.
- `ConvertVectorToLLVMPass`: concrete pass deriving from the generated base.
- `getDependentDialects`: conditionally registers LLVM, Arith, MemRef, Tensor, ArmNeon, ArmSVE, and X86 dialects based on pass options.
- `runOnOperation`: performs a greedy progressive lowering phase followed by a partial conversion to LLVM.
- Pass options used in control flow include vector contract lowering mode, vector transpose lowering mode, reassociation of FP reductions, forced 32-bit vector indices, vector alignment, Arm i8mm/BF16 lowering, and ArmNeon/ArmSVE/X86 toggles.

## Control Flow

The pass begins with a greedy pattern phase. It populates vector canonicalization, bitcast, broadcast, contract, mask, shape-cast, interleave, transpose, transfer, mask materialization, insert/extract-strided-slice, step, rank-reducing FMA, gather, from-elements, and to-elements patterns. If contract lowering is set to LLVM intrinsics, it adds vector contraction-to-matrix-multiply patterns. If transpose lowering is set to LLVM intrinsics, it adds vector transpose-to-flat-transpose patterns. Optional Arm i8mm and BF16 patterns are added for ArmNeon and/or ArmSVE depending on flags.

After the progressive phase, the pass constructs `LowerToLLVMOptions`, an `LLVMTypeConverter`, and a new pattern set. It adds vector transfer lowering and the core `populateVectorToLLVMConversionPatterns` patterns. It then builds an `LLVMConversionTarget`, marks Arith, MemRef, and unrealized casts legal, and adds architecture-specific legality/patterns when requested.

Finally, it calls `applyPartialConversion`. Failure at this stage signals pass failure.

## Dependencies

The file depends on the core Vector-to-LLVM pass header, LLVM conversion target and type converter, Arith, MemRef, Tensor, LLVM dialect, Vector lowering and rewrite patterns, ArmNeon transforms, ArmSVE transforms/legalization, X86 transforms/legalization, pass infrastructure, and the greedy rewrite driver.

## Integration Points

- Calls `populateVectorToLLVMConversionPatterns` from `ConvertVectorToLLVM.cpp`.
- Calls Vector dialect lowering population functions for progressive lowering before dialect conversion.
- Calls ArmNeon, ArmSVE, and X86 transform/legalization hooks based on pass options.
- Uses `LLVMConversionTarget` for final partial conversion, making this pass the integration point between vector lowering and LLVM export legality.

## Risks

- The initial greedy lowering ignores convergence failure; only the final partial conversion can fail the pass.
- Rank greater than 1 vector transfers are expected to be lowered by VectorToSCF or progressive transfer lowering before final conversion.
- Architecture-specific options alter both dependent dialects and legality; inconsistent option combinations can leave dialect operations illegal.
- The pass uses partial conversion, so explicitly legal non-LLVM dialect operations such as Arith and MemRef may remain.

## Test/build signals

Tests should exercise the pass with default options, LLVM intrinsic contract and transpose lowering modes, forced 32-bit vector indices, vector alignment, ArmNeon/ArmSVE/X86 legalization flags, and Arm i8mm/BF16 patterns. Build success requires generated pass declarations and all architecture-specific transform libraries linked by the CMake target.
