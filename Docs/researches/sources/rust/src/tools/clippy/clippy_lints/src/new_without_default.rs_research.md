# Research: sources/rust/src/tools/clippy/clippy_lints/src/new_without_default.rs

## Purpose
Warns when a public type has a public zero-argument safe `new() -> Self` constructor but no `Default` implementation.

## Important APIs/data structures
`NewWithoutDefault` caches `impling_types`, a `HirIdSet` of local types that implement `Default`. `create_new_without_default_suggest_msg` builds an `impl Default` suggestion that delegates to `Self::new()`.

## Control flow
`check_item` scans inherent impls, finds associated functions named `new`, filters out unsafe, doc-hidden, generic, parameterized, non-exported, and wrong-return-type functions, then checks local `Default` impls. It builds suggestions preserving impl generics, where clauses, and selected cfg attributes.

## Dependencies
Uses associated item queries, visibility data, diagnostic item lookup for `Default`, return-type helpers, source snippet and indentation utilities, and parsed cfg attributes.

## Integration points
Runs as a late item lint over impl blocks and depends on type identity between the impl self type and `new` return type.

## Risks
Suggestions around attributes and where clauses can be only maybe-correct. The lint intentionally ignores constructors whose result depends on parameters or generic method parameters.

## Test/build signals
Tests should cover generics, where clauses, cfg attributes, existing `Default`, doc-hidden or unsafe constructors, non-public APIs, wrong return types, and rustfix formatting.
