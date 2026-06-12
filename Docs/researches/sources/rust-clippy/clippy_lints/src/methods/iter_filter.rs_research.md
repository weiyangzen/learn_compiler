# Research: sources/rust-clippy/clippy_lints/src/methods/iter_filter.rs

## Purpose
`iter_filter.rs` detects filters over iterator `Option` or `Result` items that can become `flatten`. The file is part of Clippy's `methods` lint area and reports through `ITER_FILTER_IS_OK`, `ITER_FILTER_IS_SOME`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `is_method`, `pat_is_recv`, `parent_is_map`, `expression_type`. Local data structures: `FilterType`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `HasPlaceholders`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, method-call pattern matching, path and associated-item resolution, type-checking results, parent-expression inspection, and comment-aware applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, opens closure bodies and compares parameters, returned expressions, or captures, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `hir`, `rustc_lint`, `super`, `rustc_errors`, `rustc_hir`, `rustc_span`. The file relies on diagnostic symbols such as `Iterator`, `Option`, `Result`, `is_ok`, `is_some`, `map`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_filter`. It reports through `ITER_FILTER_IS_OK`, `ITER_FILTER_IS_SOME`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, `Option`, `Result`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Build signals are successful resolution of `clippy_utils`, `hir`, `rustc_lint`, `super`, `rustc_errors`, `rustc_hir`, `rustc_span` and continued availability of the diagnostic symbols `Iterator`, `Option`, `Result`, `is_ok`, `is_some`, `map`.
