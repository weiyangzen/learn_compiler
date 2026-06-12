# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/Passes.h

## Purpose
Declares the chapter 7 Toy pass factory functions used by the compiler driver.

## Important APIs/Data Structures
Forward-declares `mlir::Pass` and declares `createShapeInferencePass`, `createLowerToAffinePass`, and `createLowerToLLVMPass` under `mlir::toy`.

## Control Flow
No runtime control flow is present. Each function returns a `std::unique_ptr<Pass>` implemented in the corresponding `.cpp` file.

## Dependencies
Only depends on `<memory>` and forward declarations, keeping pass consumers decoupled from implementation headers.

## Integration Points
Included by `toyc.cpp`, lowerings, and shape inference implementation files. It is the stable public pass factory surface for Ch7.

## Risks
Factory declarations must match implementations exactly. Any new pass required by the driver must be declared here or included through another header.

## Test/Build Signals
Linking `toyc-ch7` validates the factories. Runtime signals are pass-pipeline behavior for `-emit=mlir-affine`, `-emit=mlir-llvm`, `-emit=llvm`, and `-emit=jit`.
