# Research: sources/rust-clippy/clippy_lints/src/methods/map_err_ignore.rs

## Purpose
`map_err_ignore.rs` detects `map_err(|_| ...)` that discards the original error. The file is part of Clippy's `methods` lint area and reports through `MAP_ERR_IGNORE`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_then`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: builds richer diagnostics with notes, help, or multipart suggestions, and opens closure bodies and compares parameters, returned expressions, or captures.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Result`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `map_err_ignore`. It reports through `MAP_ERR_IGNORE`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Result`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Build signals are successful resolution of `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Result`.
