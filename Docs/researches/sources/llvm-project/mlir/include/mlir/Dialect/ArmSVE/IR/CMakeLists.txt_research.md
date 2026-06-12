# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/IR/CMakeLists.txt

## Purpose
Defines TableGen and documentation generation for the ArmSVE IR dialect.

## Important APIs/Data Structures
Uses `add_mlir_dialect(ArmSVE arm_sve ArmSVE)`, `add_mlir_doc`, `mlir_tablegen(ArmSVEConversions.inc -gen-llvmir-conversions)`, and `add_mlir_dialect_tablegen_target(MLIRArmSVEConversionsIncGen)`.

## Control Flow
During configuration, CMake registers dialect op generation and documentation. During build, TableGen emits dialect/op includes and the LLVM IR conversion include consumed by conversion code.

## Dependencies
It depends on MLIR's dialect TableGen CMake helpers and on the `ArmSVE.td` definitions in the same directory.

## Integration Points
The generated targets are consumed by ArmSVE dialect libraries and LLVM export conversion libraries.

## Risks
Omitting the conversions target would leave intrinsic lowering code without generated mappings. Renaming the dialect mnemonic or TableGen stem must be coordinated with includes in the C++ headers.

## Test/Build Signals
CMake generation, `MLIRArmSVEConversionsIncGen`, dialect doc generation, and compilation of ArmSVE conversion users are the primary build signals.
