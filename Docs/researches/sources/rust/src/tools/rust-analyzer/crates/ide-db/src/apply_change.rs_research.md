# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/apply_change.rs

## Purpose

This file adds transactional IDE-state update and memory-reporting helpers to `RootDatabase`. Its primary runtime entry point is `RootDatabase::apply_change`, which cancels in-flight work, traces the incoming `ChangeWithProcMacros`, and delegates the actual mutation to the change object. The secondary entry point, `per_query_memory_usage`, is the backing implementation for rust-analyzer's memory usage command that clears query storage and reports estimated memory released per query.

## Important APIs and Data Structures

- `impl RootDatabase`: extends the central IDE database type with change application and memory diagnostics.
- `apply_change(&mut self, change: ChangeWithProcMacros)`: public mutation hook for applying file, crate graph, source root, and procedural macro changes represented by `ChangeWithProcMacros`.
- `per_query_memory_usage(&mut self) -> Vec<(String, Bytes, usize)>`: returns sorted tuples of query debug name, estimated bytes freed, and entry count.
- `profile::Bytes`: used as the memory size unit in the returned diagnostics.
- `salsa::Database`: imported for database operations such as `trigger_cancellation`.
- The local `purge_each_query!` macro describes the intended query purge pattern: measure allocated memory, obtain a query table, count entries, purge it, measure again, and record the result.

Most query entries inside `purge_each_query!` are currently commented out, so the function structure exists but the active query purge set is empty in this snapshot.

## Control Flow

`apply_change` enters a tracing span named `RootDatabase::apply_change`, calls `self.trigger_cancellation()` so stale salsa work is interrupted, emits a trace-level debug representation of the change, and finally calls `change.apply(self)`. The transaction semantics are therefore delegated to `ChangeWithProcMacros::apply`, while this wrapper establishes cancellation and observability.

`per_query_memory_usage` initializes an accumulator, defines a query-purging macro, invokes it with a commented query list, sorts accumulated records by descending freed bytes, and returns the result. If query paths are re-enabled, each macro expansion would purge one salsa query table and record memory and count signals. With the current empty active invocation, the function returns an empty sorted vector.

## Dependencies

- Depends on `crate::{ChangeWithProcMacros, RootDatabase}` for the database and update payload.
- Uses `salsa::Database` for cancellation behavior.
- Uses `profile::Bytes` for memory accounting output.
- The commented query list references many rust-analyzer database layers, including symbol index, HIR, definition, intern, expansion, line index, source, and source database extension queries. These comments document intended integration but do not compile as active references.
- Uses `tracing` spans and trace logging for instrumentation.

## Integration Points

`apply_change` is the ide-db side of the editor/server update path. Higher-level LSP or analysis code can build a `ChangeWithProcMacros` and call this method to update the shared `RootDatabase`. The cancellation call matters to all consumers using salsa queries, because applying a change invalidates assumptions held by concurrent computations.

`per_query_memory_usage` integrates with the user-facing "rust-analyzer: Memory Usage (Clears Database)" command described in the file comments. When the query list is active, it is a diagnostic and maintenance hook that can clear caches and expose which queries consume memory.

## Risks

- `apply_change` relies on `ChangeWithProcMacros::apply` for correctness. Any missing invalidation or non-transactional mutation behavior is outside this wrapper but will manifest through this entry point.
- The trace statement formats the whole change; for large changes this could be noisy or expensive when trace logging is enabled.
- `per_query_memory_usage` is currently inert because the query list is commented. Callers expecting non-empty memory diagnostics may see no per-query data.
- If query purging is re-enabled, byte accounting via `memory_usage().allocated` can be approximate and sensitive to allocator behavior, and `before - after` assumes memory decreases for each purge.
- The commented helper references query-table internals. It may need upkeep with salsa API changes before being reactivated.

## Test and Build Signals

This file has no local tests. Build coverage comes from compiling `ide-db` and from any callers that invoke `RootDatabase::apply_change` or the memory usage command. Behavioral signals should include editor update tests, rust-analyzer database invalidation tests, and manual or integration checks for the memory usage action. A useful targeted check is that applying a change cancels stale work before mutating the database and that the memory command remains valid if query purging is restored.
