# Research: sources/rust/compiler/rustc_middle/src/query/modifiers.rs

## Purpose

This file documents the query modifiers recognized by the `rustc_queries!` macro. The dummy structs give rustdoc/IDE hover targets and find-all-references anchors for modifier names used in `queries.rs`.

## Important APIs/data structures

- Marker structs: `arena_cache`, `cache_on_disk`, `depth_limit`, `desc`, `eval_always`, `feedable`, `handle_cycle_error`, `no_force`, `no_hash`, and `separate_provide_extern`.
- Module-level docs explain that these are documentation anchors rather than runtime types.

## Control flow

There is no runtime control flow. The modifiers are parsed by the procedural macro in query declarations, while this file supplies local documentation for the names.

## Dependencies

The file has no functional dependencies beyond the compiler accepting unused, non-camel-case items. Its documentation references `rustc_middle::query::modifiers` and related modifiers.

## Integration points

`queries.rs` uses these modifier names inside `rustc_queries!`. `query/plumbing.rs` receives modifier booleans after macro processing and generates behavior accordingly. IDE navigation from modifier uses can land on these marker structs.

## Risks

The docs must stay synchronized with macro behavior; stale text can mislead query authors. Adding a new macro modifier without a marker here reduces discoverability. Removing a marker does not necessarily break macro parsing, but it harms documentation and references.

## Test/build signals

Build signals are minimal because the structs are unused by design. Rustdoc/IDE checks and developer navigation are the practical validation points.
