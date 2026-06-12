# Research: sources/rust-clippy/clippy_utils/src/macros.rs

## Purpose
`macros.rs` contains macro-expansion utilities for Clippy late lints. It identifies format-like, panic, and assert macros; walks macro backtraces while skipping desugarings; detects whether a HIR node is the first node produced by a macro; stores AST `format_args!` data for later HIR analysis; and computes spans for format placeholders and removable arguments.

## Important APIs/data structures
`MacroCall` captures a macro `DefId`, `MacroKind`, `ExpnId`, and call-site `Span`. Backtrace APIs include `expn_backtrace`, `macro_backtrace`, `root_macro_call`, `matching_root_macro_call`, `first_node_in_macro`, `root_macro_call_first_node`, and `first_node_macro_backtrace`. Macro classifiers include `is_format_macro`, `span_is_local`, `expn_is_local`, `is_panic`, and `is_assert_macro`. `PanicCall` classifies panic expansions as default-message, string, display, or format calls. `FormatArgsStorage` stores AST `FormatArgs` by span in an `Arc<OnceLock<FxHashMap<Span, FormatArgs>>>`. `FormatParamUsage` identifies argument, width, or precision usage. `HirNode` abstracts over HIR nodes with `hir_id` and `span`.

## Control flow
Backtrace functions repeatedly inspect a span's `SyntaxContext`, pull the outer expansion, and move to the call site until root. `macro_backtrace` filters that expansion stream to real macros with a `macro_def_id`. `first_node_in_macro` compares the first macro expansion of a node with its parent expansion, skipping statement wrappers, to avoid linting every child produced by one macro call. Assert helpers traverse an expression without entering closures, collect original assert arguments, and then locate the panic call in the expansion; debug asserts first find the nested non-debug assert expansion. Formatting helpers find the HIR expression corresponding to an AST `FormatArgument` by comparing span data while ignoring span parents introduced during lowering.

## Dependencies
This module depends on rustc span hygiene (`ExpnId`, `ExpnData`, `ExpnKind`, `MacroKind`, `SyntaxContext`), HIR expressions and nodes, AST format-args structures, `LateContext`, diagnostic item symbols from `sym`, visitor utilities from `crate::visitors`, and `get_unique_builtin_attr` from the utility root. It also uses `ArrayVec`, `FxHashMap`, `Arc`, and `OnceLock`.

## Integration points
Lint passes use these utilities to ignore macro-generated code, report at the macro call site, or inspect macro inputs rather than desugared HIR. Format-string lints can retrieve original `FormatArgs` with `FormatArgsStorage::get`, map format arguments back to HIR expressions with `find_format_arg_expr`, and build precise spans with `format_placeholder_format_span`, `format_args_inputs_span`, and `format_arg_removal_span`. Assert and panic lints use `find_assert_args`, `find_assert_eq_args`, and `PanicCall::parse` to understand the user-facing macro invocation.

## Risks
Macro hygiene is subtle: statement-position macro expansions, nested macro inputs, and desugarings can cause first-node detection to over- or under-match. `FormatArgsStorage::set` must run exactly once before `get`, or format lints lose AST data. Span matching between AST and HIR assumes `lo`, `hi`, and context remain stable enough after lowering. Panic and assert parsing depends on internal expansion function names such as `panic_fmt`, `panic_display`, and `assert_failed`, which may change with rustc.

## Test/build signals
Relevant tests should cover nested macros, local versus external macros, statement-position macros, debug asserts, `assert_eq!` and `assert_ne!`, panic editions, custom messages, format argument removal spans, named width/precision, and incremental-compilation span parent handling. Build failures are likely when rustc changes `FormatArgs`, panic expansion names, HIR node shapes, or hygiene APIs.
