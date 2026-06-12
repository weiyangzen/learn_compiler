# Research: sources/rust-clippy/clippy_lints/src/methods/filetype_is_file.rs

## Purpose
`filetype_is_file.rs` explains that `FileType::is_file` covers only regular files and suggests the directory predicate for common negated checks. The file is part of Clippy's `methods` lint area and reports through `FILETYPE_IS_FILE`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_then`.

## Control Flow
The control path starts from `check`, then layers guards for type-checking results, and parent-expression inspection. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: builds richer diagnostics with notes, help, or multipart suggestions.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `FileType`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `filetype_is_file`. It reports through `FILETYPE_IS_FILE`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Build signals are successful resolution of `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `FileType`.
