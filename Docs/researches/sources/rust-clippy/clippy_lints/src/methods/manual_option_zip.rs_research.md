# Research: sources/rust-clippy/clippy_lints/src/methods/manual_option_zip.rs

## Purpose
`manual_option_zip.rs` detects nested `Option` combinators that manually implement `zip`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_OPTION_ZIP`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `zip_operands`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for MSRV gates, closure-body inspection, method-call pattern matching, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, opens closure bodies and compares parameters, returned expressions, or captures, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Option`, `map`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_option_zip`. It reports through `MANUAL_OPTION_ZIP`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Option`, preventing lookalike user methods from triggering most rewrites. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Option`, `map`.
