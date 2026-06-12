# Research: sources/rust/compiler/rustc_middle/src/query/inner.rs

## Purpose

This file provides the immediate runtime helpers behind generated `tcx.$query(...)`, `tcx.at(span).$query(...)`, ensure-mode calls, and feedable-query setters. It centralizes in-memory cache lookup, dep-graph read bookkeeping, execution fallback, result-only ensuring, and query feeding consistency checks.

## Important APIs/data structures

- `try_get_cached` reads a `QueryCache`, records a query cache hit, and marks the dep-node index as read.
- `query_get_at` implements normal query access.
- `query_ensure_ok_or_done` implements `ensure_ok` and `ensure_done`.
- `query_ensure_result` implements `ensure_result` for `Result<_, ErrorGuaranteed>` queries.
- `query_feed` records externally supplied values for feedable queries and compares stable hashes on duplicate feeds.

## Control flow

Normal calls first try the cache; on miss they call `QueryVTable::execute_query_fn` in `QueryMode::Get`. Ensure calls also try the cache first, then execute in `QueryMode::Ensure`. `ensure_result` may return `Ok(())` without decoding a value when incremental state proves the query green. Feeding checks for existing values, compares hashes when possible, and otherwise creates a feed dep node via `dep_graph::DepNode::construct` and `with_feed_task` before completing the cache.

## Dependencies

This module depends on `QueryCache`, `QueryVTable`, `QueryMode`, `EnsureMode`, erased value helpers, `DepNodeKey`, `TyCtxt`, spans, diagnostics, and the dep graph. It is generic over cache implementations and query keys.

## Integration points

Generated accessors in `query/plumbing.rs` call these helpers directly. `queries.rs` marks which queries get feed methods or result ensuring. The dep graph integration here keeps cache hits and fed values visible to incremental compilation.

## Risks

Incorrect cache-hit handling could miss dep-graph reads and cause incremental unsoundness. `ensure_result` relies on the invariant that a green fallible query from a successful prior compilation was effectively successful. `query_feed` can only compare duplicate values when `hash_value_fn` exists; `no_hash` feed duplicates are treated as bugs.

## Test/build signals

Signals include repeated-query cache hits, fed-query tests, incremental green-node behavior, and fallible query ensure tests. Build failures catch signature mismatches between generated accessors and these helper functions.
