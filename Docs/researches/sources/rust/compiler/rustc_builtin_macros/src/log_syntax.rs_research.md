# Research: sources/rust/compiler/rustc_builtin_macros/src/log_syntax.rs

## Purpose
This file implements the `log_syntax!` built-in macro. It pretty-prints the input token stream to stdout during expansion and otherwise expands to a valid dummy result.

## Important APIs/data structures
The sole entry point is `expand_log_syntax`. It receives an `ExtCtxt`, macro span, and `TokenStream`, then calls `rustc_ast_pretty::pprust::tts_to_string`.

## Control flow
The macro converts the token stream to a string, prints it with `println!`, and returns `DummyResult::any_valid(sp)` wrapped in `ExpandResult::Ready`. Returning `any_valid` allows the macro to appear in expression, item, and other accepted macro positions.

## Dependencies
The file depends on `rustc_ast::tokenstream::TokenStream`, `rustc_ast_pretty::pprust`, and `rustc_expand::base` macro result types.

## Integration points
`lib.rs` registers `log_syntax` as a legacy bang macro. It is a debugging/development macro whose effect is expansion-time output rather than generated code.

## Risks
Because it prints directly to stdout, output ordering and capture depend on compiler invocation and test harness behavior. It intentionally performs no validation of input tokens.

## Test/build signals
Build verifies the expander signature. Any behavioral coverage would come from UI/run-pass tests checking expansion-time output or simply from successful use in compiler tests.
