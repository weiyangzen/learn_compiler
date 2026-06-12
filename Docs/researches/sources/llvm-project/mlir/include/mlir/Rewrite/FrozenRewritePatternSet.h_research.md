# Research: sources/llvm-project/mlir/include/mlir/Rewrite/FrozenRewritePatternSet.h

## Purpose
This header defines the immutable, shareable representation of rewrite patterns used by pattern applicators and rewrite passes.

## Important APIs/Data Structures
`FrozenRewritePatternSet` owns a shared `Impl` containing operation-specific native patterns, all op-specific native pattern storage, match-any native patterns, and optional compiled PDL bytecode. `OpSpecificNativePatternListT` maps `OperationName` to raw pattern pointers. Constructors freeze a `RewritePatternSet` and optionally filter patterns by enabled or disabled debug labels.

## Control Flow
A pass builds a mutable `RewritePatternSet`, constructs a `FrozenRewritePatternSet` from it, and then gives the frozen set to `PatternApplicator` or other rewrite infrastructure. Copies share the same compiled pattern storage through `std::shared_ptr`.

## Dependencies
It depends on `mlir/IR/PatternMatch.h`, `OperationName`, `RewritePattern`, `RewritePatternSet`, DenseMap, and forward-declared PDL bytecode support.

## Integration Points
`PatternApplicator` consumes frozen native and PDL patterns. `Rewrite/PassUtil.td` exposes command-line filters that should be passed to this constructor.

## Risks
Raw pointers in op-specific maps must point into owned native pattern lists. Filtering depends on debug labels/names being set consistently. Sharing compiled pattern sets is efficient, but mutable consumers must keep per-application state outside the frozen object.

## Test/Build Signals
Tests should freeze native and PDL patterns, verify enabled/disabled label filtering, confirm copies share valid pattern storage, and run a `PatternApplicator` over op-specific and match-any patterns.
