# Research: sources/rust/compiler/rustc_type_ir/src/search_graph/global_cache.rs

## Purpose

This file implements the search graph's global cache for completed solver goals. It stores final results together with depth requirements, overflow status, dependency-tracked result data, and nested-goal metadata needed to decide whether a cache entry is currently applicable.

## Important APIs/data structures

- `Success<X>` stores a non-overflowing result, its required recursion depth, nested goals, and tracked result.
- `WithOverflow<X>` stores a result that encountered overflow, keyed by the available additional depth.
- `CacheEntry<X>` holds at most one `success` entry and multiple `with_overflow` entries by depth.
- `CacheData<'a, X>` is the returned cache-hit payload: result, required depth, overflow flag, and borrowed nested goals.
- `GlobalCache<X>` wraps a `HashMap<X::Input, CacheEntry<X>>`.
- `GlobalCache::insert` records a finalized `EvaluationResult`.
- `GlobalCache::get` checks depth and candidate applicability before returning a cached result.

## Control flow

On insert, the caller provides an `EvaluationResult` whose cycle heads must be empty. The result is wrapped with `cx.mk_tracked` and stored either in the overflow map keyed by `required_depth` or in the single success slot. If a concurrent insertion already exists, the context asserts concurrent evaluation and checks that the existing result matches.

On lookup, `get` first prefers the non-overflowing success if the available depth is sufficient and the caller's `candidate_is_applicable` predicate accepts the nested goals. If not, it checks for an overflow result exactly at the current additional depth and also requires candidate applicability.

## Dependencies

The cache depends on `search_graph::Cx` for input/result types, tracked result storage, and dependency-node integration. It uses `AvailableDepth`, `NestedGoals`, and `EvaluationResult` from the parent search graph module, plus the local `HashMap` type alias.

## Integration points

`SearchGraph::lookup_global_cache`, `lookup_global_cache_untracked`, and `insert_global_cache` are the primary callers. The cache does not determine cycle applicability itself; it delegates that to a closure because only the current search graph stack and provisional cache know whether reevaluation would encounter a cycle.

## Risks

Using a global cache entry when its nested goals would now hit a stack cycle or provisional cache entry can change solver behavior, so the applicability callback is a correctness boundary. Overflow entries are depth-specific; using them at the wrong depth would conflate recursion-limit behavior. Concurrent evaluation assumes identical results for duplicate inserts and asserts otherwise.

## Test/build signals

Search graph fuzzing and solver cycle tests are the strongest signals. Tests should cover global cache hits with and without overflow, repeated concurrent inserts, depth-limited cache applicability, and cases where nested goals make a cache entry invalid.
