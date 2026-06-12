# Research: sources/llvm-project/mlir/lib/Transforms/Utils/WalkPatternRewriteDriver.cpp

## Purpose
Implements `mlir::walkAndApplyPatterns`, a lightweight walk-based pattern rewrite driver that applies frozen rewrite patterns during a post-order traversal of reachable operations. It is intended for cases where a single structured walk is preferable to greedy fixpoint rewriting.

## Important APIs/data structures
Important APIs/data structures are `walkAndApplyPatterns`, `FrozenRewritePatternSet`, `PatternApplicator`, `PatternRewriter`, `RewriterBase::Listener`, `RegionReachableOpIterator`, `WalkAndApplyPatternsAction`, and the optional expensive-checks `ErasedOpsListener`.

## Control Flow
The driver verifies input IR when expensive checks are enabled, constructs a `PatternApplicator` with the default cost model, then walks each top-level region in post-order. Each region iterator filters unreachable blocks by computing reachability from the entry block when needed. Nested regions are pushed before the current op is rewritten, the iterator advances before rewrite to tolerate erasure of the visited op, and matching patterns are applied once per visited op.

## Dependencies
Depends on MLIR context/action tracing, operation support, pattern matching, verifier, visitors, `PatternApplicator`, LLVM debug logging, and error handling. It uses only reachable CFG blocks and explicitly excludes unsupported erasure patterns under expensive API checks.

## Integration Points
Transforms can use this driver when they want deterministic post-order pattern application without greedy re-enqueueing. Listener integration forwards rewrite notifications to callers, while expensive checks enforce the contract that patterns may erase only the matched op or descendants.

## Risks
Risks include patterns expecting greedy/fixpoint semantics, invalidating future traversal by erasing non-descendant ops when expensive checks are off, skipping unreachable blocks intentionally, and applying a pattern only once even if the rewritten op would enable another local rewrite.

## Test/build signals
Build signals are compilation with rewrite, IR, verifier, and tracing support. Test signals should exercise post-order nested-region traversal, unreachable-block skipping, listener notification, safe matched-op erasure, expensive-check verification failures, and non-greedy one-pass behavior.
