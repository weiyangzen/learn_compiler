# Research: sources/rust/compiler/rustc_macros/src/query.rs

## Purpose

This file implements the `rustc_queries!` proc macro, which parses rustc's query declaration DSL and emits a higher-order `rustc_with_all_queries!` macro. The generated macro lets other query infrastructure generate provider structs, query keys, dep-node data, and related plumbing from one authoritative query list.

## Important APIs/data structures

`QueryEntry` is either `Query` or `NonQuery`. `Query` stores doc comments, name, key pattern/type, return type, and `QueryModifiers`. `QueryModifiers` models supported modifiers such as `desc`, `cache_on_disk`, `eval_always`, `feedable`, `no_hash`, and `separate_provide_extern`.

`parse_query_modifiers` validates modifier names, detects duplicates, and requires `desc`. `make_modifiers_stream` emits the normalized modifier list. `returns_error_guaranteed` recognizes `Result<_, ErrorGuaranteed>`. `add_to_analyzer_stream` emits dead-code rust-analyzer hints.

## Control flow

Parsing loops through all input entries. Attributes are restricted to outer doc comments. `non_query Name` entries are emitted into a separate list. `query name(key: Ty) -> Ret { ... }` entries are parsed, default doc comments are synthesized from `desc` when absent, and return type absence is normalized to `-> ()`.

During emission each query becomes `fn name(KeyTy) -> Ret { modifier_list }` inside the generated macro. The macro also emits `_analyzer_hints`, and accumulates validation errors such as `feedable` plus `eval_always`.

## Dependencies

The parser uses `syn` custom keywords, token parsing, `Punctuated`, `Attribute`, `Pat`, `Type`, and `Expr`. Code generation uses `quote` and `proc_macro2::Span`. Generated code references query-provider types and modifier docs in the consuming crate.

## Integration points

The macro is central to rustc query declaration in `rustc_middle`. Other macro-rules definitions search for the emitted modifier list shape marked by the `(QMODLIST)` comment, so field ordering is part of the integration contract.

## Risks

Modifier names and ordering must remain synchronized with `rustc_middle::query::modifiers` and downstream macro parsers. The `returns_error_guaranteed` detector is syntactic and only matches a narrow `Result<_, ErrorGuaranteed>` path. Rust-analyzer hints intentionally generate unreachable functions and can break IDE support if spans or provider names change.

## Test/build signals

Primary signals are `cargo check -p rustc_macros` and building crates that invoke `rustc_queries!`. Query DSL errors are usually caught by compile-fail/UI tests in rustc query infrastructure.
