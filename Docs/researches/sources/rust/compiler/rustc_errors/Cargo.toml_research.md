# Research: sources/rust/compiler/rustc_errors/Cargo.toml

## Purpose

This manifest defines `rustc_errors`, the compiler crate responsible for diagnostic construction, emission, formatting, JSON output, markdown rendering, and integration with error codes/messages.

## Important APIs/Data Structures

The package is `rustc_errors`, edition `2024`. Dependencies include `annotate-snippets`, `anstream`, `anstyle`, `derive_setters`, `serde`, `serde_json`, `termize`, `tracing`, and internal crates such as `rustc_ast`, `rustc_data_structures`, `rustc_error_codes`, `rustc_error_messages`, `rustc_hashes`, `rustc_index`, `rustc_lint_defs`, `rustc_macros`, `rustc_serialize`, and `rustc_span`. Windows-specific dependencies enable foundation, security, and threading APIs.

## Control Flow

Cargo resolves formatting/rendering libraries and rustc internal diagnostic support crates. The crate source then uses these dependencies to emit human-readable, JSON, annotated-snippet, and markdown-related diagnostics.

## Dependencies

External dependencies handle terminal streams, styling, snippets, JSON serialization, terminal width, and tracing. Internal dependencies provide spans, error-code definitions, translatable messages, lint definitions, indexing, hashing, macros, and serialization.

## Integration Points

This crate is central to almost every compiler component that emits diagnostics. It also connects `rustc_error_codes` to `--explain` handling and `rustc_error_messages` to rendered diagnostic text.

## Risks

Dependency upgrades can alter diagnostic rendering or JSON output, which is heavily tested by UI expectations. Windows-only APIs must remain synchronized with platform code. Any manifest change can ripple through the compiler because this crate is widely depended on.

## Test/Build Signals

Signals include full compiler build success, diagnostic UI tests, JSON diagnostic tests, markdown rendering tests, terminal color/style tests, and Windows-specific build coverage.
