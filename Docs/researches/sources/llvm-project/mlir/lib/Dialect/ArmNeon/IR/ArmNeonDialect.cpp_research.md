# Research: sources/llvm-project/mlir/lib/Dialect/ArmNeon/IR/ArmNeonDialect.cpp

## Purpose
This file implements ArmNeon dialect initialization and includes the generated operation class definitions.

## Important APIs/data structures
The key API is `arm_neon::ArmNeonDialect::initialize`, which calls `addOperations` with the generated `GET_OP_LIST`. Generated code is included from `ArmNeonDialect.cpp.inc` and `ArmNeon.cpp.inc`.

## Control Flow
At dialect initialization time, MLIR registers all generated ArmNeon operations with the dialect. After initialization code, the file includes generated op class definitions with `GET_OP_CLASSES`.

## Dependencies
Dependencies include the ArmNeon dialect header and Vector IR, plus generated TableGen outputs.

## Integration Points
The dialect library exposes ArmNeon operations used by lowering patterns such as I8MM and BFMMLA contraction lowering and by downstream LLVM conversion paths.

## Risks
Most behavior is generated, so mismatches between TableGen declarations and generated include names are the main risk. The file itself contains little custom verification logic.

## Test/build signals
Built into `MLIRArmNeonDialect`. Parser/printer and lowering tests that instantiate ArmNeon ops validate that generated operation registration is working.
