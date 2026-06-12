# Research: sources/rust/compiler/rustc_builtin_macros/src/assert.rs

## Purpose
Implements expansion for the built-in `assert!` macro. It parses the condition and optional user message, selects the correct edition-aware panic macro, and emits either a simple panic path or a richer `generic_assert` capture expansion.

## Important APIs/Data Structures
- `expand_assert` is the macro entry point returning `MacroExpanderResult`.
- `Assert` stores the parsed condition expression and optional custom-message token stream.
- `parse_assert` uses the rustc parser to parse one expression plus optional comma/message tokens.
- `expr_if_not` builds `if !cond { ... }` AST expressions.
- `context::Context` is delegated to when `generic_assert` is enabled.

## Control flow
`expand_assert` first calls `parse_assert`; parse errors become `DummyResult`. It then creates a call-site span for panic hygiene and a `panic_path` closure that chooses `panic_2021` through `$crate::panic` on edition 2021 or unqualified `panic!` before that. With a custom message, it builds a panic macro call using the original tokens. Without one, it either invokes `Context::build` for captured assert diagnostics or generates a direct call to `panicking::panic` with `assertion failed: <expr>`.

## Dependencies
Depends on `rustc_ast`, `rustc_parse`, `rustc_expand`, `rustc_span`, `rustc_ast_pretty::pprust`, local `edition_panic::use_panic_2021`, local `errors`, and sibling module `assert/context.rs`.

## Integration points
Registered as a builtin macro expander by the builtin macro crate. It integrates with edition panic dispatch, the `generic_assert` feature gate, rustc diagnostics for malformed `assert!` invocations, and the AST-building helpers on `ExtCtxt`.

## Risks
Edition hygiene is sensitive: using the wrong span context would call the wrong panic macro. Parsing recovery must preserve good diagnostics for semicolon and missing-comma mistakes. The simple-message path intentionally bypasses formatting to keep braces literal; changing it can break existing assertions. `generic_assert` changes evaluation shape, so it must preserve side effects and borrowing behavior.

## Test/build signals
Relevant signals are UI tests for `assert!` parse errors, edition-specific panic expansion, feature-gated generic assert output, and bootstrap checks for `rustc_builtin_macros`. Build failures usually surface as AST construction or span-context regressions during compiler tests.
