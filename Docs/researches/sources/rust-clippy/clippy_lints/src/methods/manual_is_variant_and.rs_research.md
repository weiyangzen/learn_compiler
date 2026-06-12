# Research: sources/rust-clippy/clippy_lints/src/methods/manual_is_variant_and.rs

## Purpose
`manual_is_variant_and.rs` detects manual `Option`/`Result` boolean combinators and suggests `is_some_and`, `is_none_or`, or `is_ok_and`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_IS_VARIANT_AND`.

## Important APIs/Data Structures
Entry points: `check_map_unwrap_or_default`, `check_map`, `check_or`, `check_is_some_is_none`. Notable helpers: `new`, `fmt`, `try_from`, `try_from`, `sugg`, `emit_lint`. Local data structures: `Flavor`, `Op`, `MapFunc`. Diagnostics are emitted with `span_lint_and_sugg`, `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check_map_unwrap_or_default`, `check_map`, `check_or`, `check_is_some_is_none`, then layers guards for MSRV gates, closure-body inspection, method-call pattern matching, path and associated-item resolution, spanless expression equivalence, type-checking results, parent-expression inspection, and macro-expansion filtering. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, emits a direct replacement suggestion when spans and snippets are reliable, builds richer diagnostics with notes, help, or multipart suggestions, marks mechanically safe rewrites where the source pattern is fully recognized, opens closure bodies and compares parameters, returned expressions, or captures, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Ok`, `Option`, `Result`, `Some`, `is_none`, `is_some_and`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_is_variant_and`. It reports through `MANUAL_IS_VARIANT_AND`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Option`, `Result`, preventing lookalike user methods from triggering most rewrites. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Ok`, `Option`, `Result`, `Some`, `is_none`, `is_some_and`.
