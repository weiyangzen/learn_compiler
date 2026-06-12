# Research: sources/rust-clippy/clippy_lints/src/methods/filter_map.rs

## Purpose
`filter_map.rs` implements chain lints for `filter().map()` and `find().map()` patterns that can become `filter_map`, `find_map`, or `flatten`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_FILTER_MAP`, `MANUAL_FIND_MAP`, `OPTION_FILTER_MAP`, `RESULT_FILTER_MAP`.

## Important APIs/Data Structures
Entry points: `check_map_call`, `check`. Notable helpers: `is_method`, `is_option_filter_map`, `is_ok_filter_map`, `hir`, `is_filter_some_map_unwrap`, `is_filter_ok_map_unwrap`, `is_find_or_filter`, `acceptable_methods`. Local data structures: `OffendingFilterExpr`, `CalledMethod`, `CheckResult`. Diagnostics are emitted with `span_lint_and_sugg`, `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`, `MaybeIncorrect`.

## Control Flow
The control path starts from `check_map_call`, `check`, then layers guards for closure-body inspection, method-call pattern matching, path and associated-item resolution, spanless expression equivalence, type-checking results, and conservative applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, builds richer diagnostics with notes, help, or multipart suggestions, marks mechanically safe rewrites where the source pattern is fully recognized, downgrades rewrites where semantics or inference may change, opens closure bodies and compares parameters, returned expressions, or captures, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `hir`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Iterator`, `Option`, `Result`, `as_deref`, `as_deref_mut`, `as_mut`, `as_ref`, `clone`, `cloned`, `copied`, `expect`, `is_ok`, `is_some`, `matches_macro`, `to_owned`, `unreachable`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `filter_map`. It reports through `MANUAL_FILTER_MAP`, `MANUAL_FIND_MAP`, `OPTION_FILTER_MAP`, `RESULT_FILTER_MAP`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, `Option`, `Result`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability. The source checks side effects and early returns to avoid changing evaluation count or control flow.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `hir`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Iterator`, `Option`, `Result`, `as_deref`, `as_deref_mut`, `as_mut`, `as_ref`, `clone`, `cloned`, `copied`, `expect`, `is_ok`, `is_some`, `matches_macro`, `to_owned`, `unreachable`.
