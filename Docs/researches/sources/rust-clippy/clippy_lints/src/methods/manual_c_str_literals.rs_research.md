# Research: sources/rust-clippy/clippy_lints/src/methods/manual_c_str_literals.rs

## Purpose
`manual_c_str_literals.rs` detects manually constructed nul-terminated C string literals and suggests `c"..."` literals. The file is part of Clippy's `methods` lint area and reports through `MANUAL_C_STR_LITERALS`.

## Important APIs/Data Structures
Entry points: `check_as_ptr`, `check`, `check_from_ptr`, `check_from_bytes`. Notable helpers: `is_c_str_function`, `rewrite_as_cstr`, `get_cast_target`, `peel_ptr_cast`, `peel_ptr_cast_ancestors`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `HasPlaceholders`, `MachineApplicable`.

## Control Flow
The control path starts from `check_as_ptr`, `check`, `check_from_ptr`, `check_from_bytes`, then layers guards for MSRV gates, method-call pattern matching, path and associated-item resolution, parent-expression inspection, and macro-expansion filtering. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, matches chained method-call shapes before applying a lint, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `as_ptr`, `cast`, `expect`, `from_bytes_with_nul`, `from_bytes_with_nul_unchecked`, `from_ptr`, `unwrap`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_c_str_literals`. It reports through `MANUAL_C_STR_LITERALS`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability. Macro-origin spans are filtered or treated conservatively because source edits may not map to user code.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `as_ptr`, `cast`, `expect`, `from_bytes_with_nul`, `from_bytes_with_nul_unchecked`, `from_ptr`, `unwrap`.
