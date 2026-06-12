# Research: sources/rust/src/tools/clippy/clippy_lints/src/utils/format_args_collector.rs

## Purpose
This utility early pass collects AST `FormatArgs` nodes and stores them by span for late lints that analyze formatting macros.

## Important APIs/Data Structures
- `FormatArgsCollector` owns a `FxHashMap<Span, FormatArgs>` and shared `FormatArgsStorage`.
- `new` creates an empty collector around shared storage.
- `check_expr` records `ExprKind::FormatArgs` nodes after span normalization.
- `has_span_from_proc_macro` filters format arguments originating from proc macros.

## Control Flow
During early expression traversal, the pass identifies `FormatArgs`, skips proc-macro-origin spans, adjusts spans around surrounding tokens/frontmatter as needed, and stores the AST node in a span-keyed map. At crate end, it publishes the map to shared storage for late lints such as the `write` module.

## Dependencies
It uses Clippy `FormatArgsStorage`, source span utilities, rustc AST format args, tokenization, hygiene/proc-macro span data, `FxHashMap`, `itertools`, and early lint APIs.

## Integration Points
This pass bridges early AST-only data to late HIR lints. The `write` lint module retrieves format-argument AST nodes using the macro expansion identity and expression span.

## Risks
Span normalization is fragile because format args are produced by macro expansion and can involve proc macros or frontmatter. Incorrect keys can make late lints miss format macros or associate the wrong arguments.

## Test/Build Signals
Tests should cover print/write/format macros, proc-macro generated format args, frontmatter/token boundary cases, and retrieval by late passes. Build signals include AST `FormatArgs`, tokenizer, or hygiene API changes.
