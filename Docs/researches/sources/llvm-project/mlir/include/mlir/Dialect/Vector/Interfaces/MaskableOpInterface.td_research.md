# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Interfaces/MaskableOpInterface.td

## Purpose
`MaskableOpInterface.td` defines the operation interface for Vector operations that can be predicated by a masking operation such as `vector.mask`.

## Important APIs/Data Structures
The interface is named `MaskableOpInterface` in namespace `::mlir::vector`. Its methods are `isMasked`, `getMaskingOp`, `supportsPassthru`, and `getExpectedMaskType`. Default implementations determine whether the parent op implements `MaskingOpInterface`, return the parent cast as a masking op, and default passthru support to false.

## Control Flow
At TableGen time, the interface definition produces generated C++ interface wrappers. At runtime, `isMasked` checks the parent operation, and `getMaskingOp` casts the parent to `MaskingOpInterface`; operations may override expected-mask and passthru behavior.

## Dependencies
The file includes `mlir/IR/OpBase.td`. The default implementations reference `mlir::vector::MaskingOpInterface`, so generated code depends on the masking interface being available.

## Integration Points
`VectorOps.td` attaches this interface to operations that can be legally wrapped by `vector.mask`. `vector.mask` verification and lowering use it to identify the masked operation, validate mask types, and decide whether passthru is supported.

## Risks
The default `getMaskingOp` assumes the parent is a masking op and should only be called when that is true. Implementers must provide `getExpectedMaskType` where no default exists, or verification will be incomplete/undefined depending on generated requirements.

## Test/Build Signals
Generated interface compilation is the build signal. Behavioral tests should cover maskable ops inside and outside `vector.mask`, passthru acceptance/rejection, and mask type verification.
