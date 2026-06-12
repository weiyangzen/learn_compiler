# Research: sources/rust-bindgen/bindgen/diagnostics.rs

## Purpose

This module provides pretty diagnostic rendering for bindgen warnings and notes. It wraps `annotate_snippets` so bindgen can show titled diagnostics, optional source slices, footer annotations, and build-script-aware output.

## Important APIs and Data Structures

- `pub(crate) use annotate_snippets::Level` reexports diagnostic levels.
- `pub(crate) struct Diagnostic<'a>` stores an optional `(title, level)`, source `Slice`s, and footer annotations.
- `Diagnostic::with_title`, `add_slice`, `add_annotation`, and `display` build and render diagnostics.
- `pub(crate) struct Slice<'a>` stores optional source text, filename, and line number.
- `Slice::with_source` and `with_location` configure source display.
- `pub(crate) fn get_line(filename, line)` reads a 1-based line from a file.

## Control Flow

Callers create a default `Diagnostic`, set a title, add optional annotations and source slices, then call `display`. If no title was set, `display` returns without printing.

`display` converts footers into `annotate_snippets` annotations, appends an informational footer identifying bindgen as the diagnostic source, converts each slice with source into a `Snippet`, and renders with `Renderer::styled()`. It detects build-script invocation through a thread-local check for `CARGO_CFG_TARGET_ARCH`; build-script output is printed as `cargo:warning=` lines with a carriage-return prefix to hide Cargo's own warning label. Otherwise it prints to stderr.

`get_line` opens a file with `BufReader`, selects `line - 1` using `wrapping_sub`, and returns `Ok(Some(line))`, `Ok(None)`, or an IO error.

## Dependencies

The module depends on `annotate_snippets::{Renderer, Snippet, Level}`, `std::fmt::Write`, `std::io::{BufRead, BufReader}`, `std::fs::File`, and `Cow`.

## Integration Points

`codegen/mod.rs` uses this module under the `experimental` feature for unsupported ABI diagnostics and unsupported static variadic wrapper diagnostics when `emit_diagnostics` is enabled. Source locations from Clang are converted into filename/line/column values and passed through `get_line` plus `Slice`.

## Risks

- Build-script detection via `CARGO_CFG_TARGET_ARCH` is heuristic.
- The Cargo warning-hiding carriage-return trick is intentionally hacky and may not behave identically across terminals/locales.
- `get_line` with line `0` uses `wrapping_sub(1)`, effectively looking for an enormous index and returning `None` after scanning.
- `Slice::with_location` appends line/column to the origin string but only stores the line start, not a highlighted range.

## Test/Build Signals

There are no local tests in this file. Signals are visual correctness of emitted diagnostics, successful source-line lookup, and build-script output formatting when experimental diagnostics are exercised.
