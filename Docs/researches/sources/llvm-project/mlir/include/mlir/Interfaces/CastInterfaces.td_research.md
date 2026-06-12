# Research: sources/llvm-project/mlir/include/mlir/Interfaces/CastInterfaces.td

## Purpose
Defines the TableGen operation interface for cast-like MLIR operations.

## Important APIs and Data Structures
`CastOpInterface` declares static `areCastCompatible(TypeRange inputs, TypeRange outputs) -> bool`. Its extra trait declaration wires `foldTrait` to `impl::foldCastInterfaceOp`, and its verifier delegates to `impl::verifyCastInterfaceOp`.

## Control Flow
Concrete operations implement static compatibility. Generated verification calls the shared verifier, which checks operation operands/results against that compatibility contract. Folding attempts to remove no-op casts.

## Dependencies
Includes `mlir/IR/OpBase.td`; generated C++ depends on declarations in `CastInterfaces.h`, `TypeRange`, `Attribute`, and `OpFoldResult`.

## Integration Points
Attached to cast operations across dialects so generic canonicalization and verification can reason about cast compatibility.

## Risks
Compatibility is static and must account for all legal arity/type combinations. An overly permissive implementation admits invalid IR; an overly strict one rejects valid casts or blocks folding.

## Test and Build Signals
TableGen generation, cast verifier tests, and canonicalization tests for no-op casts are the primary signals.
