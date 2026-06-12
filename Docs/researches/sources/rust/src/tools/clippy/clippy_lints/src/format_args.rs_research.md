# Research: sources/rust/src/tools/clippy/clippy_lints/src/format_args.rs

## Purpose
Implements a multi-lint pass for format-like macros: `FORMAT_IN_FORMAT_ARGS`, `POINTER_FORMAT`, `TO_STRING_IN_FORMAT_ARGS`, `UNINLINED_FORMAT_ARGS`, `UNNECESSARY_DEBUG_FORMATTING`, `UNNECESSARY_TRAILING_COMMA`, `UNUSED_FORMAT_SPECS`, and `USELESS_BORROWS_IN_FORMATTING`.

## Important APIs/Data Structures
`FormatArgs<'tcx>` stores `FormatArgsStorage`, MSRV/config, type-to-MSRV data, and caches for derived-debug/pointer analysis. `FormatArgsExpr` performs per-macro checks over rustc `FormatArgs`, placeholders, argument positions, and format options.

## Control Flow
`check_expr` recognizes format macros and builds a `FormatArgsExpr`. It checks trailing commas, placeholder templates, useless borrows, unused specs, useless widths, nested `format!`, `to_string`, debug formatting of displayable path types, pointer formatting, and format-args capture inlining when MSRV allows. Pointer debug recursively inspects derived `Debug` ADTs with recursion/caching guards.

## Dependencies
Uses rustc format AST, macro utilities, MSRV helpers, trait selection, type normalization, HIR/typeck adjustments, diagnostics, `itertools`, `arrayvec`, and Clippy source helpers.

## Integration Points
Central late pass for format macro policy. It shares parsed format args with other formatting lints and respects edition/MSRV behavior.

## Risks
Format string rewriting is highly span-sensitive. Inlining must avoid numbered-argument breakage, macros, mixed arguments depending on config, and multiline suggestion display issues. Recursive pointer analysis must avoid cycles.

## Test/Build Signals
Tests should cover every lint, format macro varieties, edition 2021 capture, panic/assert pre-2021 behavior, width/precision arguments, derived debug containing pointers, displayable `Path`/`OsStr`, deref/to_string adjustments, useless borrows, trailing commas, and multiline fixes.
