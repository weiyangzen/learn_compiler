# Research: sources/llvm-project/mlir/include/mlir/Interfaces/IndexingMapOpInterface.h

## Purpose
This header exposes C++ declarations for `IndexingMapOpInterface` and declares the verifier used by generated interface code. It supports operations that describe operand access patterns through affine indexing maps.

## Important APIs/Data Structures
The custom declaration is `mlir::detail::verifyIndexingMapOpInterface(Operation *op)`. The header includes `AffineMap`, builtin attributes/types, and op definitions, then includes `mlir/Interfaces/IndexingMapOpInterface.h.inc`.

## Control Flow
Operations include this header to gain the generated interface wrapper. Implementations provide indexing maps and shape hooks; verification can call the detail verifier through the generated interface or manual op verifiers.

## Dependencies
Dependencies are MLIR affine map support, builtin attributes/types, operation definitions, and generated interface declarations. The verifier implementation is provided outside this header.

## Integration Points
Structured operations, tiling, loop-bound inference, and shape/subview construction use this interface to map between loop iteration domains and operand shapes.

## Risks
The comment says the verifier checks invariants of `StructuredOpInterface`, but the symbol is for `IndexingMapOpInterface`; consumers should rely on the symbol name and behavior, not the stale wording. Missing linkage to the verifier implementation can break builds.

## Test/Build Signals
Compilation validates generated include availability and verifier declaration use. Behavioral tests should exercise affine map count/operand alignment and static loop range inference through implementing ops.
