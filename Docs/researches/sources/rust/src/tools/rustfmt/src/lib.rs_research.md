# Research: sources/rust/src/tools/rustfmt/src/lib.rs

## Purpose

`lib.rs` is the rustfmt crate root. It declares rustc-private dependencies, exposes the public API, registers internal formatting modules, defines crate-level error/report/session types, and provides helpers for formatting standalone snippets and code blocks. It is the primary integration point used by callers that run rustfmt over files or stdin text.

## Important APIs and Data Structures

- `ErrorKind` describes user-visible and operational failures: line overflow, trailing whitespace, deprecated or invalid attributes, I/O, module resolution, parse errors, version mismatch, lost comments, and invalid glob patterns.
- `FormattedSnippet` holds a formatted snippet plus line ranges that were deliberately not formatted.
- `FormatReport` aggregates `FormattingError`s, tracks reported error classes, stores non-formatted ranges, and exposes `has_warnings` plus display/formatter integration.
- `Session<'b, T: Write>` owns the active `Config`, output writer, `Emitter`, accumulated `ReportedErrors`, and source-file state for one rustfmt run.
- `Input` represents either a real file path or text from stdin-like input.
- `create_emitter` selects the concrete output emitter from `EmitMode`.
- `format_snippet` and `format_code_block` are crate-local helpers used by macro definition formatting and comment code-block formatting.

The crate publicly re-exports configuration types, `FormatReportFormatter`, and diff types such as `ModifiedChunk` and `ModifiedLines`.

## Control Flow

External callers construct a `Session` with a `Config` and optional output writer, then call `Session::format`. That delegates to `format_input_inner` elsewhere in the crate, returning a `FormatReport` or `ErrorKind`. `Session::new` creates the configured emitter and emits any header; `Drop` emits the footer. Error accessors report operational, parsing, formatting, check, diff, unformatted-code, and macro-format failures.

`FormatReport` starts empty, appends errors per `FileName`, and updates aggregate booleans in `ReportedErrors`. Formatting errors are classified so downstream callers can distinguish operational failures from check failures or unformatted-code failures.

`format_snippet` wraps a snippet formatting run in `panic::catch_unwind`, forces stdout/quiet/no-parse-error settings, optionally treats macro definitions as unformatted-code errors, and returns `None` on parse, formatting, panic, or macro failure. `format_code_block` wraps incomplete code in `fn main()`, formats with Unix newlines, removes the wrapper, unindents the result, and rejects ambiguous over-width output.

## Dependencies

The crate root depends on rustc AST/span crates, `thiserror`, term output, I/O, panic handling, and many internal modules. It declares the module graph for item, expression, macro, match, list, parsing, source-map, rewrite, visitor, emitter, and configuration logic. `format_code_block` specifically depends on `comment::LineClasses`, `shape::Indent`, and `utils::indent_next_line`.

## Integration Points

`lib.rs` integrates with external consumers through public re-exports and `Session`. Internally, it connects emitters, formatting reports, parsing/module resolution, and snippet-formatting helpers. `macros.rs` calls `crate::format_snippet` and `crate::format_code_block` when it attempts to format macro definition bodies. Comment formatting can also use code-block formatting to normalize Rust snippets embedded in comments.

The `Input::to_directory_ownership` helper feeds module-resolution behavior by detecting whether a file has an adjacent directory with the same stem, indicating owned submodule layout.

## Risks

The main risks are incorrect error classification, emitter lifecycle mismatches, panic containment hiding actionable bugs, and newline/range accounting errors when snippet wrappers are removed. `FormatReport` uses `Rc<RefCell<_>>`, so callers get shared mutable report state; this is convenient for aggregation but requires disciplined borrowing. `format_code_block` intentionally returns `None` for long lines because it cannot distinguish successful formatting from failed formatting with long strings/comments.

Because this is the crate root, module visibility and public re-exports are also compatibility-sensitive. Adding or moving modules can affect downstream users and tests.

## Test and Build Signals

The file includes unit tests for `format_snippet` and `format_code_block`, including parse-failure containment, newline expectations, and complex wrapped code blocks. Broader build signals are successful compilation of the rustfmt crate and integration tests that exercise `Session::format` across `EmitMode`s. Report formatter tests should verify that `FormatReport` booleans match line overflow, trailing whitespace, lost comments, parse errors, diffs, and macro failures.
