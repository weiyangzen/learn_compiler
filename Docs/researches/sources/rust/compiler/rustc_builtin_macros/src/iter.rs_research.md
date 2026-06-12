# Research: sources/rust/compiler/rustc_builtin_macros/src/iter.rs

## Purpose
This file implements the experimental `iter!` built-in macro, which turns a plain closure expression into a generator-style closure by setting its coroutine kind to `Gen`.

## Important APIs/data structures
The entry point is `expand`. `parse_closure` parses the token stream into an expression and expects `ast::ExprKind::Closure`. It constructs `CoroutineKind::Gen` with dummy node IDs for the closure and return-position impl trait.

## Control flow
`expand` calls `parse_closure` and returns the parsed closure as a eager expression result or a dummy result on parse errors. `parse_closure` parses one expression, verifies it is a closure, rejects closures that already have a coroutine kind, sets `c.coroutine_kind`, and rejects trailing tokens.

## Dependencies
The module uses `ExtCtxt` parsing, `rustc_ast` closure/coroutine types, `rustc_errors::PResult`, and `rustc_expand::base` macro result helpers. Diagnostics are direct `span_err` calls rather than structured errors from `errors.rs`.

## Integration points
`lib.rs` registers `iter` as a legacy bang macro. Later compiler phases see an ordinary closure AST node marked as a generator coroutine and lower/type-check it using normal coroutine infrastructure.

## Risks
The macro is narrow and relies on AST coroutine internals. Dummy node IDs must be replaced or tolerated by later passes. Because diagnostics are simple and early, invalid closure syntax or already-async/gen closures may produce parser follow-on messages.

## Test/build signals
No in-file tests exist. The expected signals are parser/UI tests for `iter!` accepting plain closures, rejecting non-closures, rejecting async/gen closures, and ensuring the resulting generated closure type participates in generator semantics.
