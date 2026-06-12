# Research: sources/llvm-project/mlir/lib/Conversion/ArmSMEToLLVM/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArmSMEToLLVM` conversion library for lowering ArmSME operations to LLVM-level SME intrinsics.

## Important APIs/data structures
The target is declared with `add_mlir_conversion_library`. It compiles `ArmSMEToLLVM.cpp`, exposes the public conversion header directory, depends on generated pass declarations, and links the ArmSME transform/dialect, transform, LLVM common conversion, and LLVM dialect libraries.

## Control Flow
CMake creates a conversion target and ensures pass include generation precedes compilation. Public link libraries provide tile allocation, ArmSME operation definitions, and LLVM conversion support.

## Dependencies
The target depends on `MLIRConversionPassIncGen` and publicly links `MLIRArmSMETransforms`, `MLIRArmSMEDialect`, `MLIRTransforms`, `MLIRLLVMCommonConversion`, and `MLIRLLVMDialect`.

## Integration Points
Consumers link this library to run the ArmSME-to-LLVM pass or call conversion pattern population and legality configuration helpers. It is part of the later ArmSME lowering pipeline after higher-level tile operations have been exposed.

## Risks
The source uses additional dialect operations from Arith, Vector, SCF, MemRef, and ControlFlow through included headers and generated operations; dependency coverage may be transitive today. If transitive dependencies are tightened, explicit CMake links may be needed.

## Test/build signals
Successful build and linkage of the ArmSME-to-LLVM pass are the primary signals. Undefined symbols involving tile allocation, LLVM conversion helpers, or ArmSME intrinsic ops should be traced to this target.
