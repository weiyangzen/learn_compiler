# Research: sources/rust-clippy/clippy_lints/src/methods/join_absolute_paths.rs

## Purpose
`join_absolute_paths.rs` detects `Path::join` with an absolute-looking literal argument. The file is part of Clippy's `methods` lint area and reports through `JOIN_ABSOLUTE_PATHS`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `Unspecified`.

## Control Flow
The control path starts from `check`, then layers guards for type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: builds richer diagnostics with notes, help, or multipart suggestions.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Path`, `PathBuf`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `join_absolute_paths`. It reports through `JOIN_ABSOLUTE_PATHS`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Path`, `PathBuf`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Build signals are successful resolution of `clippy_utils`, `rustc_ast`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Path`, `PathBuf`.
