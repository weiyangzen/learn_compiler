# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/inspect/mod.rs

## Purpose

This file is the local inspect module facade for the solver. It re-exports public inspect data types from `rustc_type_ir::solve::inspect` and exposes the local proof-tree builder implementation to the `solve` crate module.

## Important APIs and Data Structures

- `pub use rustc_type_ir::solve::inspect::*;` makes shared inspect types available through `crate::solve::inspect`.
- `mod build;` includes the local proof-tree construction implementation.
- `pub(in crate::solve) use build::*;` exposes `ProofTreeBuilder` and `EvaluationStepBuilder` only inside `crate::solve`.

## Control Flow

There is no runtime control flow in this file beyond module loading and re-export resolution. Its effect is compile-time organization: solver code can refer to `inspect::ProbeKind`, `inspect::GoalEvaluation`, and builder types through a single module path.

## Dependencies

The facade depends directly on `rustc_type_ir::solve::inspect` for stable inspect data structures and on the sibling `build.rs` module for local construction logic.

## Integration Points

- `solve/search_graph.rs` refers to `inspect::ProofTreeBuilder`.
- `eval_ctxt/mod.rs` and `eval_ctxt/probe.rs` refer to inspect builders and inspect kinds through this module.
- The public re-export avoids requiring every solver file to import both `rustc_type_ir` inspect types and local builder types separately.

## Risks

The file is small, but visibility is important. Widening the builder export could expose mutable proof-tree internals outside the solver, while narrowing it would break search graph and eval-context integration. Name collisions are possible if upstream `rustc_type_ir::solve::inspect` adds types with the same names as local builder exports.

## Test and Build Signals

Build coverage is the main signal. If upstream inspect APIs change, imports through this facade will fail quickly in dependent solver modules. Runtime behavior is covered by `inspect/build.rs`, not this facade.
