# Research: sources/rust-clippy/clippy_lints/src/option_env_unwrap.rs

## Purpose
Warns on `option_env!(...).unwrap()` or `.expect()` because `env!` provides compile-time failure instead of runtime panic.

## Important APIs/Data Structures
Defines `OPTION_ENV_UNWRAP` and `OptionEnvUnwrap` as an `EarlyLintPass`.

## Control Flow
`check_expr` matches method calls named `unwrap` or `expect` whose receiver span is directly expanded from `option_env!`, then emits a help diagnostic.

## Dependencies
Uses rustc AST expression kinds, `is_direct_expn_of`, symbols, and `span_lint_and_help`.

## Integration Points
Registered as an early lint pass, so it operates before HIR type checking and relies on macro expansion span information.

## Risks
Because it is span-based, unusual macro wrapping can affect detection. It does not rewrite automatically.

## Test/Build Signals
Tests should cover `unwrap`, `expect`, non-`option_env` receivers, nested macros, and diagnostic help text.
