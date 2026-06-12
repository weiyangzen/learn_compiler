# Research: sources/rust/compiler/rustc_data_structures/src/obligation_forest/mod.rs

## Purpose
`ObligationForest` tracks outstanding trait-style obligations, their dependency/backtrace relationships, success/error state, deduplication caches, and cycle processing. It is designed for fixpoint-style processing where obligations may spawn subobligations.

## Important APIs/Data Structures
Key traits are `ForestObligation`, `ObligationProcessor`, and `OutcomeTrait`. Public data types include `ProcessResult::{Unchanged, Changed, Error}`, `Outcome`, and `Error`. Internally, `Node` stores an obligation, `Cell<NodeState>`, dependents, parent marker, and `ObligationTreeId`. The forest owns active, done, and per-tree error caches.

## Control Flow
`register_obligation` inserts roots unless already done/active/failed in-tree. `process_obligations` repeatedly scans pending nodes, calls processor hooks, registers children, marks success/waiting states, processes cycles, and compresses away done/error nodes. Errors propagate through parents and dependents via `error_at`. `compress` rewrites node indices and updates caches after removal.

## Dependencies
The module uses `ThinVec`, tracing, `FxHashMap`, `FxHashSet`, cells, hash-map entries, and a Graphviz submodule.

## Integration Points
Trait selection code can provide an `ObligationProcessor` to perform domain-specific shallow checks, cycle handling, and outcome collection. Graphviz dumping and unit tests inspect internal forest behavior.

## Risks
This is hot code with index-heavy mutable state. `active_cache` can intentionally become stale if a processor mutates an obligation, so compression must defensively retain/remove entries. Cycle handling and parent/dependent propagation are correctness-critical for diagnostics and avoiding overflow.

## Test/Build Signals
`tests.rs` covers success propagation, diamonds, orphaned dependencies, per-tree caches, simultaneous registration/error, and rollback-style conversion to errors.
