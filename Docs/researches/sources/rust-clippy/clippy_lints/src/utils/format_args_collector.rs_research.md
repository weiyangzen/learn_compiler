# Research: sources/rust-clippy/clippy_lints/src/utils/format_args_collector.rs

## Purpose

`utils/format_args_collector.rs` defines an early pass that collects AST `FormatArgs` nodes into `FormatArgsStorage`, making original format-argument structure available to later lints such as the write/print lint family.

## Important APIs and Data Structures

- `FormatArgsCollector` owns a `FxHashMap<Span, FormatArgs>` and a shared `FormatArgsStorage`.
- `check_expr()` records `ExprKind::FormatArgs` by expression span with parent removed.
- `has_span_from_proc_macro()` filters format arguments whose spans appear to have been reassigned by proc macros.

## Control Flow

During early expression traversal, format-args expressions are cloned into the map unless `has_span_from_proc_macro()` detects suspicious source gaps between the format string and explicit arguments. At crate end, the map is moved into shared storage. The proc-macro heuristic walks hygiene chains and tokenizes the source between argument spans, requiring only commas, identifiers, and equals signs.

## Dependencies

The file depends on `clippy_utils::macros::FormatArgsStorage`, AST `FormatArgs`, rustc hygiene utilities, source text helpers, tokenization, itertools tuple windows, and `FxHashMap`.

## Integration Points

It bridges early AST-only format data with late HIR macro-call lints. Later passes query `FormatArgsStorage` using macro expansion information and expression spans.

## Risks

The proc-macro span heuristic is conservative and may skip valid cases or accept unusual formatting. Cloning `FormatArgs` depends on AST structure stability. Incorrect span keys would prevent late passes from finding collected data.

## Test and Build Signals

Tests should cover normal `format!`, `print!`, named and positional arguments, comments/whitespace between args, proc-macro-generated format strings, and storage lookup by later lints. Build signals include AST `FormatArgs` and hygiene API compatibility.
