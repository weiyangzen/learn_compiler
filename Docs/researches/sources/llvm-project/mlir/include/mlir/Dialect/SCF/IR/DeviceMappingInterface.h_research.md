# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/IR/DeviceMappingInterface.h

## Purpose
Public C++ include wrapper for generated SCF device mapping attribute interfaces.

## Important APIs/Data Structures
Includes `mlir/IR/OpDefinition.h` and generated `DeviceMappingAttrInterface.h.inc`, exposing `DeviceMappingAttrInterface`, `DeviceMaskingAttrInterface`, and related generated C++ support.

## Control Flow
No runtime control flow is defined. The header's role is to place generated interface declarations in the correct include context.

## Dependencies
Depends on the TableGen output from `DeviceMappingInterface.td` and MLIR operation definition support.

## Integration Points
Included by `SCF.h` and by dialects defining attributes that can map `scf.forall` work to device resources.

## Risks
Generated interface availability is build-order sensitive. Attribute implementers must provide all required methods or generated interface use will fail at compile time.

## Test/Build Signals
Compilation of SCF and any mapping attribute dialects validates the interface wrapper. IR tests with `scf.forall` mapping arrays validate parser/verifier integration indirectly.
