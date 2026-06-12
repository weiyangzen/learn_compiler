# Research: sources/llvm-project/mlir/include/mlir/Interfaces/AlignmentAttrInterface.td

## Purpose
Defines an operation interface for operations carrying an optional alignment attribute and exposing it as `llvm::MaybeAlign`.

## Important APIs and Data Structures
`AlignmentAttrOpInterface` declares `getMaybeAlign() -> llvm::MaybeAlign` with default interface and trait implementations. The implementation expects a concrete `getAlignment()` accessor.

## Control Flow
The default method retrieves the optional alignment, returns empty for missing/non-positive values, checks power-of-two with `llvm::isPowerOf2_64`, and returns `MaybeAlign(value)` only for valid alignments.

## Dependencies
Includes `mlir/IR/OpBase.td`. Generated C++ depends on operation accessors, LLVM alignment utilities, and integer attribute semantics.

## Integration Points
ODS operations with alignment attributes can attach this interface to expose a uniform alignment query to transformations and lowerings.

## Risks
Operations must provide `getAlignment()` with compatible optional integer semantics. Invalid non-power-of-two values are defensively converted to no alignment, which may hide verifier gaps.

## Test and Build Signals
TableGen generation and operation compile tests validate the interface. Runtime tests should cover absent, zero, negative, non-power-of-two, and valid alignments.
