# Research: sources/rust/compiler/rustc_builtin_macros/src/compile_error.rs

## Purpose
Implements the `compile_error!` builtin macro, emitting a compiler error with a user-provided string literal and producing a dummy expansion.

## Important APIs/Data Structures
- `expand_compile_error` is the macro entry point.
- `get_single_str_from_tts` parses and validates the single string argument.
- The resolver method `mark_scope_with_compile_error` records that the current scope contains an explicit compile error.

## Control flow
The expander requests a single string from the token stream. Pending parse results cause retry; parse diagnostics return dummy output. On success, it emits `span_err` with the literal text, marks the current expansion scope as containing `compile_error!`, and returns `DummyResult` tied to the emitted guarantee.

## Dependencies
Uses `rustc_expand::base`, `rustc_ast::tokenstream::TokenStream`, `rustc_span::Span`, and local utility `get_single_str_from_tts`.

## Integration points
Integrates with macro expansion diagnostics and resolver scope bookkeeping so downstream stages know an error was intentionally emitted in that scope.

## Risks
The macro must not accept non-string or multiple arguments. Losing the resolver mark could affect later diagnostics or conditional compilation behavior. Returning an inappropriate dummy category could cause cascading parse errors.

## Test/build signals
Tests should cover simple messages, non-string arguments, too many arguments, macro use in different syntactic positions, and behavior inside cfg/expanded scopes.
