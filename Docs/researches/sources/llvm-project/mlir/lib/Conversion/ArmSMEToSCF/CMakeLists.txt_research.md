# Research: sources/llvm-project/mlir/lib/Conversion/ArmSMEToSCF/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArmSMEToSCF` conversion library for lowering ArmSME tile load/store operations into SCF loops.

## Important APIs/data structures
The target is created with `add_mlir_conversion_library`. It compiles `ArmSMEToSCF.cpp`, exposes the conversion header directory, depends on generated pass declarations, and links ArmSME dialect and MLIR transforms.

## Control Flow
CMake registers one conversion target. Generated conversion pass headers must be available before compiling the source. Public link libraries are propagated to downstream consumers.

## Dependencies
The target depends on `MLIRConversionPassIncGen` and publicly links `MLIRArmSMEDialect` and `MLIRTransforms`.

## Integration Points
Pipelines link this target to convert high-level ArmSME tile memory operations before lower-level ArmSME-to-LLVM lowering.

## Risks
The source directly uses Arith, SCF, and Vector dialect operations; these may be provided transitively by current dependencies. If dependency boundaries are tightened, this CMake target may need explicit links for those dialects.

## Test/build signals
Successful build of `MLIRArmSMEToSCF` and pass execution in ArmSME conversion tests are the main signals. Link errors for SCF, Arith, or Vector operations would indicate missing explicit dependencies.
