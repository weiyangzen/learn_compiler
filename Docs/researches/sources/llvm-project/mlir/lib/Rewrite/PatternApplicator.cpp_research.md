# Research: sources/llvm-project/mlir/lib/Rewrite/PatternApplicator.cpp

## Purpose
Implements pattern selection and application over a `FrozenRewritePatternSet` using a user-provided cost model.

## Important APIs/data structures
`PatternApplicator` owns sorted native op-specific and any-op pattern lists plus optional `PDLByteCodeMutableState`. Main APIs are `applyCostModel`, `walkAllPatterns`, and `matchAndRewrite`.

## Control Flow
`applyCostModel` updates PDL benefits, filters impossible native patterns, computes dynamic benefits, and sorts lists highest-first. `matchAndRewrite` first collects PDL matches, then interleaves op-specific, any-op, and PDL candidates by benefit, checks `canApply`, executes the pattern inside an MLIR action, calls success/failure callbacks, and cleans up bytecode state.

## Dependencies
Depends on `PatternApplicator.h`, local `ByteCode.h`, LLVM debug logging, and debug-only scope exit/listener helpers.

## Integration Points
Used by greedy rewrite drivers and other MLIR rewriting infrastructure that need deterministic best-benefit pattern application.

## Risks
Pattern application may invalidate the root operation, so debug dumping captures an isolated parent first. PDL mutable state must be cleaned even after failed attempts; this file does so at the end of each match/rewrite call.

## Test/build signals
Rewrite driver tests should verify benefit ordering, impossible pattern filtering, PDL/native interleaving, callbacks, and rewrite failure handling.
