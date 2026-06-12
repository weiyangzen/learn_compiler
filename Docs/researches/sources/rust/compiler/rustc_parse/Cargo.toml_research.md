# Research: sources/rust/compiler/rustc_parse/Cargo.toml

## Purpose
This manifest declares the `rustc_parse` compiler crate. It identifies the crate name, version, Rust edition, and all direct dependencies needed for parsing, lexing integration, diagnostics, spans, session state, AST construction, pretty-printing, and Unicode/literal handling.

## Important APIs/Data Structures
- The `[package]` table defines `name = "rustc_parse"`, `version = "0.0.0"`, and `edition = "2024"`.
- The `[dependencies]` table lists local compiler crates by relative path and third-party crates by version.
- Tidy markers `# tidy-alphabetical-start` and `# tidy-alphabetical-end` mark dependency sections that must remain alphabetized.
- `[dev-dependencies]` is present but empty, also surrounded by tidy markers.

## Control Flow
Cargo reads this file before compiling the crate. The manifest has no runtime flow; its effect is declarative. Cargo resolves the local path dependencies and external versions, then builds `rustc_parse` with Rust 2024 edition semantics.

## Dependencies
- External crates: `bitflags`, `rustc-literal-escaper`, `thin-vec`, `tracing`, `unicode-normalization`, and `unicode-width`.
- Local compiler crates: `rustc_ast`, `rustc_ast_pretty`, `rustc_data_structures`, `rustc_errors`, `rustc_feature`, `rustc_index`, `rustc_lexer`, `rustc_macros`, `rustc_session`, and `rustc_span`.
- The manifest assumes the surrounding compiler workspace provides the referenced `../rustc_*` crates.

## Integration Points
- `rustc_lexer` supplies low-level tokens used by `src/lexer/mod.rs`.
- `rustc_errors`, `rustc_macros`, `rustc_session`, and `rustc_span` support the diagnostics defined in `src/errors.rs` and emitted by lexer/parser code.
- `rustc_ast` and `rustc_ast_pretty` connect parser output and token formatting with the rest of the compiler frontend.
- Unicode and literal dependencies support identifier normalization, width-aware diagnostics, and escape validation.

## Risks
- Removing or renaming local path dependencies will break parser modules at compile time.
- Changing the edition can affect lexing and parsing behavior, especially for edition-gated syntax such as reserved prefixes and guarded strings.
- Tidy expects the marked dependency ranges to remain alphabetized.
- Version bumps of low-level lexer, literal, or Unicode crates can alter diagnostics or tokenization behavior.

## Test/Build Signals
- Primary signal is successful workspace build of `rustc_parse`.
- Tidy should accept the alphabetical dependency ranges.
- Parser and lexer UI tests provide behavioral coverage for dependencies exposed through this manifest.
