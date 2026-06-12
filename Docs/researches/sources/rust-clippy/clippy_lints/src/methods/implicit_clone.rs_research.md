# Research: sources/rust-clippy/clippy_lints/src/methods/implicit_clone.rs

## Purpose
`implicit_clone.rs` detects clone-like conversion methods used through deref and suggests explicit `clone`. The file is part of Clippy's `methods` lint area and reports through `IMPLICIT_CLONE`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `is_clone_like`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for trait implementation checks, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, marks mechanically safe rewrites where the source pattern is fully recognized, and confirms the relevant standard trait relationship instead of relying on method names alone.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `OsStr`, `Path`, `ToOwned`, `ToString`, `to_os_string`, `to_owned`, `to_path_buf`, `to_string`, `to_vec`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `implicit_clone`. It reports through `IMPLICIT_CLONE`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Path`, `ToOwned`, `ToString`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `OsStr`, `Path`, `ToOwned`, `ToString`, `to_os_string`, `to_owned`, `to_path_buf`, `to_string`, `to_vec`.
