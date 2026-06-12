# Research: sources/rustfmt/src/lib.rs

## Purpose

`lib.rs` is the crate root and public library entry point for rustfmt. It enables the private rustc crates rustfmt depends on, declares the formatter modules, re-exports the public configuration/report/diff APIs, and defines the top-level formatting session model used by clients. It also provides internal helpers for formatting snippets and comment code blocks, which are reused by macro-definition formatting.

## Important APIs/data structures

- `ErrorKind` is the public error taxonomy for formatting: line overflow, trailing whitespace, deprecated/bad attributes, I/O, module resolution, parse errors, version mismatch, lost comments, and invalid ignore globs. `is_comment` distinguishes lost-comment formatting failures.
- `FormattedSnippet` carries a formatted snippet string plus `non_formatted_ranges`; `unwrap_code_block` adjusts wrapped comment-code line ranges after removing the synthetic `fn main` wrapper.
- `FormatReport` is the shared report container. Internally it holds a reference-counted, mutable `(FormatErrorMap, ReportedErrors)` and a list of non-formatted ranges. It appends per-file formatting errors, tracks high-level error flags, exposes `has_warnings`, and renders through `FormatReportFormatter`.
- `Session<'b, T: Write>` owns a `Config`, optional output writer, accumulated `ReportedErrors`, a `SourceFile`, and an `Emitter`. `Session::format` is the main public call; `override_config` temporarily swaps configuration for scoped formatting.
- `Input` represents either a real file path or raw text. `file_name` normalizes it to `FileName`, and `to_directory_ownership` detects module-directory ownership for file inputs.
- `create_emitter` maps `EmitMode` and backup settings to concrete emitter implementations.
- `static_regex!` is a crate-local helper macro wrapping a `OnceLock<Regex>`.

## Control flow

Session creation calls `create_emitter`, emits an optional header, and stores the chosen emitter. `Session::format` delegates to the lower-level formatting path in this crate, returning a `FormatReport` or `ErrorKind`. On drop, a session emits the footer if it has an output writer.

`format_snippet` clones the configuration, forces stdout/quiet/no parse errors, optionally enables `error_on_unformatted` for macro definitions, runs a nested `Session` on `Input::Text`, and catches panics. It returns `None` if formatting failed, produced no output for nonempty input, reported macro format failure, or panicked.

`format_code_block` wraps incomplete comment code in a synthetic `fn main`, indents lines using `LineClasses` and `indent_next_line`, forces Unix newlines for the internal pass, calls `format_snippet`, removes the wrapper, unindents the body, and rejects suspicious lines exceeding `max_width`.

`FormatReport::append` records raw errors and updates aggregate flags via `track_errors`; those flags then drive `Session::has_*` accessors and formatter output.

## Dependencies

This file directly depends on rustc private crates for AST and span symbols, `thiserror` for error display, and terminal output for the deprecated `fancy_print`. Internally it wires together `config`, `emitter`, `formatting`, `format_report_formatter`, `modules`, `parse`, `shape`, `utils`, and the many formatter modules declared here.

## Integration points

External callers use the re-exported `Config`, `Input`, `Session`, `FormatReport`, and diff/report types from this root. Internal formatter modules call `format_snippet` and `format_code_block`, especially macro formatting in `macros.rs`, to reparse and format generated or macro-substituted code. The module declarations here define the compilation boundary for `items`, `lists`, `macros`, `matches`, and the rest of rustfmt.

## Risks

- `format_snippet` intentionally swallows panics; this protects callers but can obscure the exact failure cause.
- The nested session logic treats empty output for nonempty input as failure, so emitter behavior changes can affect snippet formatting.
- `format_code_block` wraps incomplete code in `fn main`; line-range shifting and unindent heuristics can misclassify unusual comments or long strings.
- `FormatReport` uses shared interior mutability, so adding new error categories requires careful updates to `track_errors` and public predicates.
- The crate is tightly coupled to rustc private APIs and AST shapes, making compiler upgrades risky.

## Test/build signals

The local unit tests cover panic resistance for malformed snippets, formatting complete snippets, rejecting overlong comment code blocks, and formatting complex code blocks. Build health depends on rustc-private compatibility and on every declared module compiling against the same `Config`, `Rewrite`, `Emitter`, and AST contracts.
