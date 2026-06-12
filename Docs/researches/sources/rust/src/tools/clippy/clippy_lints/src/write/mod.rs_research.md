# Research: sources/rust/src/tools/clippy/clippy_lints/src/write/mod.rs

## Purpose
This module declares and coordinates Clippy's print/write formatting lints: literal folding, stdout/stderr print restrictions, newline-specific macro suggestions, empty-string newline macros, and debug-format usage.

## Important APIs/Data Structures
- Lints: `PRINT_LITERAL`, `PRINT_STDERR`, `PRINT_STDOUT`, `PRINT_WITH_NEWLINE`, `PRINTLN_EMPTY_STRING`, `USE_DEBUG`, `WRITE_LITERAL`, `WRITE_WITH_NEWLINE`, and `WRITELN_EMPTY_STRING`.
- `Write` stores `FormatArgsStorage`, the current outermost `Debug` impl owner, and `allow_print_in_tests`.
- Child modules `empty_string`, `literal`, `use_debug`, and `with_newline` implement focused checks.
- `is_debug_impl` detects `impl Debug` contexts.

## Control Flow
The pass tracks entry/exit of outermost `impl Debug` items to suppress `USE_DEBUG` inside custom debug formatting. `check_expr` locates root print/write macro calls, maps diagnostic names to user macro names, reports stdout/stderr restrictions except allowed test/build-script cases, retrieves stored `FormatArgs`, skips expanded format args, and delegates newline, empty-string, literal, and debug-format checks by macro family.

## Dependencies
It depends on Clippy config, diagnostics, macro root detection, `FormatArgsStorage`, test detection, rustc HIR item/expression structures, diagnostic symbols for formatting macros, and parent/child module lint constants.

## Integration Points
This module is the late-pass consumer of `utils/format_args_collector.rs`. It sits at the intersection of macro expansion metadata, AST `FormatArgs`, and HIR expression traversal.

## Risks
Macro identification and format-args retrieval must align across early and late passes. Build-script and test exceptions are policy-sensitive. Debug suppression only tracks the outermost `impl Debug`, so nested item behavior depends on traversal order.

## Test/Build Signals
Tests should cover all macro families, stdout/stderr restrictions, test/build-script exceptions, `impl Debug` suppression, generated format args, and delegation to child checks. Build signals include macro diagnostic symbol or `FormatArgsStorage` API changes.
