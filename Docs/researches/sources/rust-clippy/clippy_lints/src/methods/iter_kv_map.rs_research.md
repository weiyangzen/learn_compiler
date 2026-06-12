# Research: sources/rust-clippy/clippy_lints/src/methods/iter_kv_map.rs

## Purpose
`iter_kv_map.rs` detects map iteration over key/value tuples and suggests `keys`, `values`, `into_keys`, or `into_values`. The file is part of Clippy's `methods` lint area and reports through `ITER_KV_MAP`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for MSRV gates, closure-body inspection, path and associated-item resolution, type-checking results, and macro-expansion filtering. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, opens closure bodies and compares parameters, returned expressions, or captures, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `super`, `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`. The file relies on diagnostic symbols such as `BTreeMap`, `HashMap`, `flat_map`, `into_iter`, `map`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_kv_map`. It reports through `ITER_KV_MAP`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `BTreeMap`, `HashMap`, preventing lookalike user methods from triggering most rewrites. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `super`, `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span` and continued availability of the diagnostic symbols `BTreeMap`, `HashMap`, `flat_map`, `into_iter`, `map`.
