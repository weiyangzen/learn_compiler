# Research: sources/llvm-project/mlir/include/mlir/Rewrite/PatternApplicator.h

## Purpose
This header declares the engine that applies a frozen group of rewrite patterns to operations using a caller-provided cost model.

## Important APIs/Data Structures
`ApplyPatternAction` is a tracing action emitted around pattern application and records the pattern debug name. `PatternApplicator` stores a reference to `FrozenRewritePatternSet`, per-operation sorted native pattern lists, match-any patterns, and mutable PDL bytecode state. `CostModel` maps a `Pattern` to a `PatternBenefit`.

## Control Flow
A caller constructs the applicator from a frozen set, applies a cost model, and calls `matchAndRewrite` for an operation. The applicator tries eligible patterns, invokes optional `canApply`, `onFailure`, and `onSuccess` callbacks, and rewrites through a `PatternRewriter`. `walkAllPatterns` visits available patterns for analysis or diagnostics.

## Dependencies
It depends on `FrozenRewritePatternSet`, MLIR action tracing, `PatternRewriter`, PDL bytecode mutable state, and rewrite pattern abstractions.

## Integration Points
Greedy rewrite drivers, canonicalization, and conversion infrastructure use this class to order and apply native and PDL patterns. Tracing integrates with MLIR action infrastructure.

## Risks
The frozen pattern set must outlive the applicator. A cost model that returns `impossibleToMatch` can silently discard patterns. Callback failure semantics are subtle because `onSuccess` can invalidate a match and continue searching.

## Test/Build Signals
Tests should verify benefit ordering, default cost model behavior, callback ordering, skipped patterns, failed and successful rewrites, PDL pattern execution, and emitted tracing action labels.
