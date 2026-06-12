# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Passes.h

## Purpose
This header exposes Linalg pass constructors and pass registration declarations generated from `Passes.td`. It is the public include for clients that need to create or register Linalg passes.

## Important APIs/Data Structures
The file includes `Transforms.h`, `Utils.h`, and `mlir/Pass/Pass.h`, then includes `Passes.h.inc` twice under `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION`. The generated include supplies pass option structs, constructors, and registration routines.

## Control Flow
Including the header expands generated declarations. Code that wants pass constructors uses the declarations under `GEN_PASS_DECL`; code that wants to register command-line pipeline entries uses the generated registration block.

## Dependencies
The header depends on the pass definitions in `Passes.td`, MLIR pass infrastructure, and Linalg transform/util headers. It forward-declares `func::FuncOp`, reflecting that several Linalg passes operate on functions or function-like operations.

## Integration Points
This is consumed by tools, pipelines, and library initialization code that register or instantiate Linalg passes. It bridges the declarative pass definitions in TableGen to C++ pass pipelines.

## Risks
Any mismatch between `Passes.td` and generated C++ consumers appears as compile failures or missing pass registrations. Including transform utilities here increases the impact of dependency churn in Linalg transform headers.

## Test/Build Signals
Build should generate and compile `Passes.h.inc`. Runtime signals include `mlir-opt` recognizing the pass names from `Passes.td` and pass pipeline tests exercising options and dependent dialect loading.
