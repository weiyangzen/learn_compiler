# Research: sources/rust/compiler/rustc_builtin_macros/src/trace_macros.rs

## Purpose
This file implements `trace_macros!`, a built-in macro that toggles macro expansion tracing on or off.

## Important APIs/data structures
The entry point is `expand_trace_macros`. It inspects a `TokenStream` for a single token that is exactly the keyword `true` or `false`, reports `errors::TraceMacros` otherwise, and calls `ExtCtxt::set_trace_macros`.

## Control flow
The expander reads the first token, maps `true` to enabled and `false` to disabled, flags any missing, invalid, or extra token as an error, updates the expansion context only when valid, and returns `DummyResult::any_valid(sp)`.

## Dependencies
The file depends on token stream iteration, `rustc_span::kw`, macro result types from `rustc_expand::base`, and the `TraceMacros` diagnostic from `crate::errors`.

## Integration points
`lib.rs` registers `trace_macros` as a legacy bang macro. The setting affects later macro expansion tracing in the same compilation context.

## Risks
The macro accepts only bare keywords, not expressions that evaluate to booleans. Because it returns a generic valid dummy result, parser context issues are mostly delegated to macro invocation placement.

## Test/build signals
Validation comes from UI tests for valid toggles, invalid arguments, extra arguments, and emitted macro tracing output. Crate compilation checks the expander signature and diagnostic type.
