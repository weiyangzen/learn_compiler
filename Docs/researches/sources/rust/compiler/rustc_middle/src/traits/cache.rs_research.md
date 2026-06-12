# Research: sources/rust/compiler/rustc_middle/src/traits/cache.rs

## Purpose

`traits/cache.rs` defines a small dependency-tracked cache used by trait selection and evaluation. It stores candidate-selection results together with dep-graph nodes so cache hits preserve incremental compilation dependencies.

## Important APIs/Data Structures

`WithDepNodeCache<Key, Value>` wraps a `Lock<FxHashMap<Key, WithDepNode<Value>>>`. Its public methods are `get`, which reads the dep node and clones the cached value, and `insert`, which stores a value with a `DepNodeIndex`. `WithDepNode<T>` pairs a dep node with the cached value and has internal `new` and `get` helpers.

## Control Flow

Callers insert a completed selection/evaluation result with the dep-node index that justified it. On lookup, `WithDepNodeCache::get` locks the map, finds the entry, calls `WithDepNode::get`, records the dep-graph read through `tcx.dep_graph.read_index`, and returns a clone of the cached result.

## Dependencies

The module depends on `FxHashMap`, `Lock`, `DepNodeIndex`, `TyCtxt`, and `Hash`/`Clone` bounds. It is intentionally generic and does not know about specific trait query key or value types.

## Integration Points

`traits/select.rs` aliases this cache as `SelectionCache` and `EvaluationCache`. Trait resolution code can use those aliases to cache canonical or environment-indexed candidate computations without losing incremental dependency tracking.

## Risks

The cache clones keys and values, so large values could add memory or CPU cost. Incorrect dep-node association would make incremental reuse unsound. The map is protected by a lock, so hot trait-resolution paths can be sensitive to contention or excessive cache churn.

## Test/Build Signals

Build signals are successful type checking of the `SelectionCache` and `EvaluationCache` aliases. Test signals are incremental compilation tests where cached trait results are invalidated when their dep nodes change, plus trait-resolution tests that exercise repeated selection/evaluation without stale answers.
