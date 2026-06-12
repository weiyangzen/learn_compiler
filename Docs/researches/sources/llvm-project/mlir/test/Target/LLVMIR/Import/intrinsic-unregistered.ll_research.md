# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/intrinsic-unregistered.ll

## Purpose
This test validates import of LLVM intrinsics without dedicated MLIR operations through generic `llvm.call_intrinsic` operations.

## Important APIs/Data Structures
It covers AArch64 intrinsics such as `llvm.aarch64.ldxr.p0`, NEON vector intrinsics, `llvm.gcroot`, rounding intrinsics, and a RISC-V crypto intrinsic with argument attributes. Expected MLIR includes declarations where needed and `llvm.call_intrinsic` with intrinsic names, operand/result types, and attributes such as `llvm.elementtype`.

## Control Flow
Each function calls one unregistered intrinsic and returns. The GC test includes a function with a garbage collector name.

## Dependencies
It depends on `mlir-translate -import-llvm -split-input-file`, FileCheck, and fallback intrinsic import logic.

## Integration Points
Generic intrinsic import provides coverage for target-specific or newly added LLVM intrinsics before MLIR models them structurally.

## Risks
Intrinsic overloading, pointer elementtype attributes, vector signatures, and argument attributes must be preserved. Dropping these details can make later LLVM export invalid.

## Test/Build Signals
FileCheck validates `llvm.call_intrinsic` names, signatures, returns, and relevant operand attributes for each intrinsic case.
