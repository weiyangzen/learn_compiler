# Research: sources/rust/src/tools/clippy/clippy_utils/src/macros.rs

## Purpose

`macros.rs` provides macro-expansion utilities for Clippy late lints. It identifies format-like, panic, and assert macros; walks macro expansion backtraces while skipping desugarings; detects the first HIR node produced by a macro; stores original AST `format_args!` data for later HIR analysis; and computes precise spans for format placeholders and argument removals.

## Important APIs/data structures

- `MacroCall` records a macro `DefId`, `MacroKind`, `ExpnId`, and call-site `Span`.
- Backtrace APIs include `expn_backtrace`, `macro_backtrace`, `root_macro_call`, `matching_root_macro_call`, `first_node_in_macro`, `root_macro_call_first_node`, and `first_node_macro_backtrace`.
- Classifiers include `is_format_macro`, `span_is_local`, `expn_is_local`, `is_panic`, and `is_assert_macro`.
- `PanicCall` classifies panic expansion shapes as default message, pre-2021 string, display argument, or format call.
- `FormatArgsStorage` stores AST `FormatArgs` in an `Arc<OnceLock<FxHashMap<Span, FormatArgs>>>`.
- `FormatParamUsage` identifies whether a format parameter appears as an argument, width, or precision.
- `HirNode` abstracts over HIR nodes with `hir_id` and `span`.

## Control flow

Expansion traversal starts from a span's `SyntaxContext`, repeatedly reads the outer expansion, then moves to the expansion call site until root. `macro_backtrace` filters that stream to real macro expansions with a `macro_def_id`. `first_node_in_macro` compares a node's first macro expansion with its parent expansion, skipping statement wrappers, so lints can handle one macro call once instead of reporting on every generated child.

Assert helpers walk an expression without entering closures, collect macro input arguments, then locate the panic call generated inside the macro expansion. Debug asserts first search for the nested non-debug assert expansion. `PanicCall::parse` recognizes internal panic and assertion failure functions by HIR call shape and path segment name. Formatting helpers locate a `format_args!` descendant under an expansion, fetch the stored AST data by normalized span, map AST format arguments back to HIR expressions by span data, and derive spans for format specifiers and removable arguments.

## Dependencies

The module depends on rustc HIR expressions and nodes, AST format-args structures, `LateContext`, lint context access, span hygiene types (`ExpnId`, `ExpnData`, `ExpnKind`, `MacroKind`, `SyntaxContext`), diagnostic item symbols from `sym`, `get_unique_builtin_attr`, and visitor utilities from `crate::visitors`. It also uses `ArrayVec`, `FxHashMap`, `Arc`, and `OnceLock`.

## Integration points

Lint passes use these utilities to ignore or special-case macro-generated code, report at macro call sites, and inspect user macro inputs rather than only desugared HIR. Format-string lints use `FormatArgsStorage::get`, `find_format_arg_expr`, `format_placeholder_format_span`, `format_args_inputs_span`, and `format_arg_removal_span`. Assert and panic lints use `find_assert_args`, `find_assert_eq_args`, and `PanicCall::parse` to understand user-facing macro invocations.

## Risks

Macro hygiene is subtle around statement-position expansions, nested macro inputs, and desugarings, so first-node detection can over-match or under-match. `FormatArgsStorage::set` must be called exactly once before late lint lookups. AST-to-HIR span matching assumes stable `lo`, `hi`, and context values while ignoring span parents introduced during lowering. Panic/assert parsing depends on rustc expansion internals such as `panic_fmt`, `panic_display`, and `assert_failed`.

## Test/build signals

Useful tests cover nested macros, local versus external macros, statement-position macro calls, debug asserts, `assert!`, `assert_eq!`, `assert_ne!`, panic edition differences, custom panic messages, format argument removal spans, named width and precision parameters, and incremental-compilation span parent handling. Build failures are likely when rustc changes `FormatArgs`, HIR expression shapes, panic expansion names, or hygiene APIs.
