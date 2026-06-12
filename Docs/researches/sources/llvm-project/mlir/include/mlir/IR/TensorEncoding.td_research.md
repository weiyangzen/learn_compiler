# Research: sources/llvm-project/mlir/include/mlir/IR/TensorEncoding.td

## Purpose
Defines the TableGen attribute interface for tensor encodings that can verify their use on a ranked tensor type.

## Important APIs and Data Structures
`VerifiableTensorEncoding` is an `AttrInterface` in the `::mlir` namespace. Its key method is a verifier hook that receives a diagnostic emitter and the tensor type using the encoding, allowing encoding attributes to reject incompatible shapes, element types, maps, or layout metadata.

## Control Flow
The generated interface dispatches verification from tensor/type construction or validation code into the concrete encoding attribute implementation. The interface itself only defines the contract; concrete encodings supply the actual checks.

## Dependencies
Includes `mlir/IR/OpBase.td` and relies on generated attribute-interface infrastructure. It pairs with `TensorEncoding.h`, which includes the generated declarations for C++ users.

## Integration Points
Dialect-specific tensor encoding attributes implement this interface to participate in tensor-type verification. Tensor type parsing, construction, and dialect verifiers can query it when an encoding attribute is present.

## Risks
Encoding attributes without this interface may not provide centralized compatibility checks. Implementations must report useful diagnostics through the provided emitter and avoid assuming only one tensor rank or element type unless explicitly enforced.

## Test and Build Signals
Build checks should generate `TensorEncInterfaces.h.inc`. Runtime tests should cover valid encodings, invalid rank/shape combinations, invalid element types, and diagnostic quality from concrete implementations.
