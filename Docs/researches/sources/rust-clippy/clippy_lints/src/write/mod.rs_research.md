# Research: sources/rust-clippy/clippy_lints/src/write/mod.rs

## Purpose

`write/mod.rs` defines the print/write lint family and the `Write` late pass. It reports stdout/stderr debugging prints, literals in format arguments, debug formatting, `print!`/`write!` calls ending with newlines, and empty-string newline macros.

## Important APIs and Data Structures

- Lints declared here: `PRINT_LITERAL`, `PRINT_STDERR`, `PRINT_STDOUT`, `PRINT_WITH_NEWLINE`, `PRINTLN_EMPTY_STRING`, `USE_DEBUG`, `WRITE_LITERAL`, `WRITE_WITH_NEWLINE`, and `WRITELN_EMPTY_STRING`.
- `Write` stores `FormatArgsStorage`, the outermost `impl Debug` owner, and `allow_print_in_tests`.
- Submodules `empty_string`, `literal`, `use_debug`, and `with_newline` implement focused checks.
- `is_debug_impl()` detects `impl Debug` blocks.

## Control Flow

`check_item()` and `check_item_post()` track whether traversal is inside the outermost `impl Debug`, suppressing `USE_DEBUG` there. `check_expr()` identifies root macro calls, maps diagnostic names to macro names, reports stdout/stderr macros unless allowed in tests or build scripts, fetches original `FormatArgs`, skips expanded format strings, and dispatches to newline, empty-string, literal, and debug-format helpers.

## Dependencies

The pass depends on Clippy configuration, macro-call utilities, collected format-args storage, test detection, rustc diagnostic names for formatting macros and `Debug`, HIR item/expression APIs, and diagnostic helpers.

## Integration Points

It is the coordinator for write/print-related lints. It relies on `FormatArgsCollector` running earlier, and its helper submodules assume the parent has already identified supported macros and local format strings.

## Risks

Macro identification and storage lookup must stay synchronized. Build scripts are exempt from stdout warnings, and test exemptions are configurable. Suppressing `USE_DEBUG` only inside `impl Debug` requires correct outermost tracking. Expanded format strings are skipped, which reduces false positives but creates false negatives.

## Test and Build Signals

Tests should cover all print/eprint/write/writeln macros, build scripts, test functions with config, literals, debug formatting inside and outside `impl Debug`, trailing newlines, empty strings, expanded format args, and missing format-args storage. Build signals include macro diagnostic names and format-args storage APIs.
