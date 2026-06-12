# Research: sources/rust/compiler/rustc_infer/src/traits/project.rs

## Purpose
This file implements the inference-context-local projection cache for associated type and associated const normalization. The cache stores in-progress, ambiguous, recursive, error, and normalized projection results and participates in snapshot rollback.

## Important APIs/Data Structures
`ProjectionCacheStorage` owns a `SnapshotMapStorage`. `ProjectionCache` is the logged mutable facade. `ProjectionCacheKey` combines an alias term and parameter environment. `ProjectionCacheEntry` records states including `NormalizedTerm { ty, complete }`. `Normalized<T>` carries a normalized value and its derived obligations; `MismatchedProjectionTypes` wraps projection type errors.

## Control Flow
`try_start` inserts `InProgress` or returns an existing entry as a cache hit. `insert_term` replaces an in-progress entry with a normalized term unless the entry is already marked `Recur`. `complete` marks derived obligations as evaluated and clears them when the evaluation result fully applies considering regions. `ambiguous`, `recur`, and `error` update the current entry to terminal states. Snapshot rollback reverses map updates through `ProjectionCacheStorage::reverse`.

## Dependencies
The file depends on `snapshot_map`, `Rollback`, `EvaluationResult`, `rustc_middle::ty`, `InferCtxtUndoLogs`, and local predicate obligations.

## Integration Points
Projection normalization and trait evaluation use this cache to avoid repeated associated item normalization and to detect recursion. Fulfillment contexts re-register cached obligations unless completion says they can be skipped.

## Risks
Cache keys may contain inference variables; rollback is mandatory because speculative resolutions can otherwise poison later inference. Entries can become stranded after type variables resolve, and the implementation intentionally leaves them in place. Clearing obligations is safe only for results that must apply considering regions.

## Test/Build Signals
Signals include associated type normalization tests, recursive projection tests, trait evaluation cache behavior, snapshot rollback tests, and performance-sensitive trait resolution benchmarks.
