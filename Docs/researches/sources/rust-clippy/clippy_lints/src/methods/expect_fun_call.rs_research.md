# Research: sources/rust-clippy/clippy_lints/src/methods/expect_fun_call.rs

## Purpose
`expect_fun_call.rs` detects eager function calls inside `expect` messages and suggests lazy `unwrap_or_else` panic construction. The file is part of Clippy's `methods` lint area and reports through `EXPECT_FUN_CALL`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `get_arg_root`, `contains_call`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for method-call pattern matching, type-checking results, and HIR expression visiting. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `std`, `super`. The file relies on diagnostic symbols such as `Option`, `Result`, `as_ref`, `as_str`, `format_macro`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `expect_fun_call`. It reports through `EXPECT_FUN_CALL`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Option`, `Result`, preventing lookalike user methods from triggering most rewrites.

## Risks
The source checks side effects and early returns to avoid changing evaluation count or control flow.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `std`, `super` and continued availability of the diagnostic symbols `Option`, `Result`, `as_ref`, `as_str`, `format_macro`.
