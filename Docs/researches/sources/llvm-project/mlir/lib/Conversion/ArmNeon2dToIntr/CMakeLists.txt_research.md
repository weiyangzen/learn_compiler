# Research: sources/llvm-project/mlir/lib/Conversion/ArmNeon2dToIntr/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArmNeon2dToIntr` conversion library for lowering Arm Neon 2D operations to intrinsic-oriented Arm Neon operations.

## Important APIs/data structures
The build target is declared with `add_mlir_conversion_library`. It compiles `ArmNeon2dToIntr.cpp`, exports the conversion header directory, depends on conversion pass include generation, and links ArmNeon, Vector, pass, transform, IR, and Arith-related libraries.

## Control Flow
CMake creates one conversion target and ensures `MLIRConversionPassIncGen` is available before compilation. The target publishes all linked libraries as public dependencies.

## Dependencies
The target depends on `MLIRConversionPassIncGen`, LLVM `Core`, `MLIRArithDialect`, `MLIRArmNeonDialect`, `MLIRPass`, `MLIRTransforms`, `MLIRIR`, and `MLIRVectorDialect`.

## Integration Points
MLIR tools and pipelines link this target to use the ArmNeon 2D-to-intrinsic pass before later Arm Neon lowering stages.

## Risks
Some linked dependencies, such as Arith, may be inherited from generated pass or broader conversion conventions rather than direct source use. Dependency changes should track future pattern additions.

## Test/build signals
Build success of `MLIRArmNeon2dToIntr` and pass availability in MLIR conversion tools are the main signals. Link errors for `Sdot2dOp`, `SdotOp`, or `vector::ShapeCastOp` indicate missing dialect dependencies.
