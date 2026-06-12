# Research: sources/rust-clippy/clippy_lints/src/methods/manual_contains.rs

## Purpose
`manual_contains.rs` detects `iter().any(|x| x == needle)` over slices and suggests `contains`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_CONTAINS`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `try_get_eligible_arg`, `can_replace_with_contains`. Local data structures: `EligibleArg`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, path and associated-item resolution, type-checking results, and macro-expansion filtering. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, opens closure bodies and compares parameters, returned expressions, or captures, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as no prominent `sym::` diagnostic names. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_contains`. It reports through `MANUAL_CONTAINS`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code. The source checks side effects and early returns to avoid changing evaluation count or control flow.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols no prominent `sym::` diagnostic names.
