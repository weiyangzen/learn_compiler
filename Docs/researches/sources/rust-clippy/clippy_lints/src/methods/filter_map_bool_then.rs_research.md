# Research: sources/rust-clippy/clippy_lints/src/methods/filter_map_bool_then.rs

## Purpose
`filter_map_bool_then.rs` detects `filter_map` closures that return `bool::then` and can be split into `filter` plus `map`. The file is part of Clippy's `methods` lint area and reports through `FILTER_MAP_BOOL_THEN`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `find_bindings_from_pat`, `can_filter_and_then_move_to_closure`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, method-call pattern matching, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: builds richer diagnostics with notes, help, or multipart suggestions, marks mechanically safe rewrites where the source pattern is fully recognized, opens closure bodies and compares parameters, returned expressions, or captures, and matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `super`, `clippy_utils`, `rustc_ast`, `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`. The file relies on diagnostic symbols such as `Iterator`, `bool_then`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `filter_map_bool_then`. It reports through `FILTER_MAP_BOOL_THEN`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code. The source checks side effects and early returns to avoid changing evaluation count or control flow. Mutability and borrow interactions are a key risk for the suggested replacements.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `super`, `clippy_utils`, `rustc_ast`, `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span` and continued availability of the diagnostic symbols `Iterator`, `bool_then`.
