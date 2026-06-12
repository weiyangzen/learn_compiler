# Research: sources/rust/compiler/rustc_builtin_macros/src/env.rs

## Purpose
This file implements the compile-time `env!` and `option_env!` macro expanders. It reads values from rustc's logical environment override map first and the host process environment second, then emits string or `Option<&'static str>` AST expressions and records environment dependencies.

## Important APIs/data structures
The main APIs are `expand_env` and `expand_option_env`. `lookup_env` centralizes environment lookup and returns `Symbol` or `std::env::VarError`. `is_cargo_env_var`, `KNOWN_CARGO_VARS`, and `find_similar_cargo_var` provide Cargo-specific diagnostics and typo suggestions.

## Control flow
`expand_option_env` parses exactly one string expression, eagerly expands it with `expr_to_string`, records the environment dependency, then emits `None::<&'static str>` for missing variables, `Some("value")` for present variables, or a diagnostic for non-Unicode values. `expand_env` parses one or two expressions, validates both as strings, optionally accepts a custom error message, records depinfo, and either emits a string literal or an appropriate missing/non-Unicode diagnostic.

## Dependencies
The module uses parsing/string extraction helpers from `crate::util`, environment diagnostics from `crate::errors`, AST expression constructors from `ExtCtxt`, `rustc_span::Symbol`, and `rustc_span::edit_distance::edit_distance` for Cargo typo matching. It also mutates `cx.sess.env_depinfo` so incremental/rebuild logic knows which compile-time variables were observed.

## Integration points
`lib.rs` registers `env` and `option_env` as legacy bang macros. The expanders integrate with `--env-set` through `sess.opts.logical_env`, with diagnostics that distinguish Cargo build-script-only variables from ordinary environment variables, and with eager macro expansion so inputs like `concat!` can become string literals before validation.

## Risks
Compile-time environment lookup is reproducibility-sensitive; failing to record both present and absent variables in `env_depinfo` could break incremental correctness. Non-Unicode values must be rejected even for `option_env!` when the variable exists. Cargo variable typo heuristics are helpful but can become stale if `KNOWN_CARGO_VARS` is not maintained.

## Test/build signals
There are no in-file tests. Expected validation is via rustc UI tests for `env!`, `option_env!`, non-string arguments, missing variables, Cargo-specific messages, custom messages, and non-Unicode behavior on supported platforms. Crate compilation also verifies path construction for `Option::Some` and `Option::None`.
