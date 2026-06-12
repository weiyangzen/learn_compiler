# Research: sources/llvm-project/mlir/include/mlir/Interfaces/MemOpInterfaces.td

## Purpose
This TableGen file defines interfaces for memory operations related to memory-space casts: consumers that can bubble casts downward and cast operations that describe source/target pointer-like values.

## Important APIs/Data Structures
`MemorySpaceCastConsumerOpInterface` defines `bubbleDownCasts(OpBuilder &) -> FailureOr<std::optional<SmallVector<Value>>>`. `MemorySpaceCastOpInterface` defines `getSourcePtr`, `getTargetPtr`, `isValidMemorySpaceCast`, `cloneMemorySpaceCastOp`, `isSourcePromotable`, verification, and static helper `getIfPromotableCast`.

## Control Flow
A consumer attempts to absorb incoming cast-like operands. It may mutate in place and return `std::nullopt`, or create a replacement value list and let the caller erase/replace the original operation. Cast ops expose source/target ptr-like values, validate memory-space changes, clone compatible casts, and declare whether their source can be promoted for bubbling.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references `PtrLikeTypeInterface`, `TypedValue`, `OpBuilder`, `FailureOr`, `SmallVector`, and generated op-interface infrastructure.

## Integration Points
Memory-space cast canonicalization and bubbling passes use these interfaces to push casts closer to users or fold them into consumers. Dialects with memref/pointer-like casts implement the cast interface to participate.

## Risks
Implementations must not erase or replace the original operation inside `bubbleDownCasts`; that is the caller's responsibility. In-place bubbling must not create new operations or require further IR mutation. New result values must remain compatible with original op results, and IR must remain valid at every point.

## Test/Build Signals
Tests should cover in-place vs replacement bubbling, invalid casts, source promotability filtering, clone behavior, result compatibility, and IR validity after failure. Build success requires generated interface code and verifier helper definitions.
