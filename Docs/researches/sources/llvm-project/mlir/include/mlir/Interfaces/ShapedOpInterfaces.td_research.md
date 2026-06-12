# Research: sources/llvm-project/mlir/include/mlir/Interfaces/ShapedOpInterfaces.td

## Purpose
This TableGen file defines `ShapedDimOpInterface`, a compact operation interface for ops that return the dimension of a tensor, memref, or other shaped value.

## Important APIs/Data Structures
The interface requires `getShapedValue() -> Value` and `getDimension() -> OpFoldResult`. Verification delegates to `verifyShapedDimOpInterface`.

## Control Flow
An implementing operation exposes the source shaped value and dimension operand/attribute. Generic analyses query those two methods and can reason about the dimension result without knowing the concrete op.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references MLIR `Value` and `OpFoldResult`. The verifier is declared in the matching C++ header.

## Integration Points
Tensor and memref dimension operations can implement this interface for folding, shape reification, bounds inference, and canonicalization. It provides a common hook for dimension-extracting ops across dialects.

## Risks
The interface is small and depends heavily on verifier quality. If an op returns an invalid dimension or a non-shaped value, generic consumers may infer wrong bounds or shapes. Dynamic dimensions require consumers to handle SSA and attribute forms uniformly.

## Test/Build Signals
Tests should cover constant and dynamic dimensions, shaped operand validation, verifier diagnostics, and use by shape/dim canonicalizations. Build success requires generated interface code and verifier implementation.
