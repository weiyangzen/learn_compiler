# Research: sources/llvm-project/mlir/lib/Dialect/ArmSVE/Transforms/CMakeLists.txt

## Purpose

`ArmSVE/Transforms/CMakeLists.txt` defines the `MLIRArmSVETransforms` library target that contains ArmSVE conversion and rewrite pattern implementations.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRArmSVETransforms ...)` compiles `LegalizeForLLVMExport.cpp`, `LegalizeVectorStorage.cpp`, and `LowerContractToSVEPatterns.cpp`.
- `DEPENDS` includes `MLIRArmSVEConversionsIncGen` and `MLIRArmSVEPassIncGen`.
- Public link libraries include `MLIRArmSVEDialect`, `MLIRFuncDialect`, `MLIRVectorDialect`, `MLIRIR`, `MLIRLLVMCommonConversion`, and `MLIRLLVMDialect`.

## Control Flow

During configuration, CMake creates one transform library from the three source files and wires generated conversion/pass headers before compilation. Public dependencies are exported for consumers such as transform ops or MLIR conversion pipelines.

## Dependencies

The library depends on ArmSVE generated conversion and pass definitions, ArmSVE dialect IR, Func and Vector dialects, core MLIR IR, LLVM common conversion utilities, and LLVM dialect support.

## Integration Points

This target provides the pattern-population and pass-creation functions used by ArmSVE lowering pipelines and transform dialect operations. It is the main build target for ArmSVE transforms below the dialect IR layer.

## Risks

Adding a new transform source without updating this list leaves it out of the build. Missing generated dependencies can create race conditions. Link dependencies must cover both conversion patterns and generated pass infrastructure.

## Test/build signals

Build signals include successful generation of ArmSVE conversion/pass inc files and successful link of `MLIRArmSVETransforms`. Test signals include ArmSVE LLVM export legalization tests, vector storage legalization tests, and contraction lowering tests.
