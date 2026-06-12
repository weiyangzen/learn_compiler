# Research: sources/rust-clippy/clippy_lints/src/methods/io_other_error.rs

## Purpose
`io_other_error.rs` detects `io::Error::new(ErrorKind::Other, e)` and suggests `io::Error::other(e)`. The file is part of Clippy's `methods` lint area and reports through `IO_OTHER_ERROR`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for MSRV gates, path and associated-item resolution, and macro-expansion filtering. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, builds richer diagnostics with notes, help, or multipart suggestions, marks mechanically safe rewrites where the source pattern is fully recognized, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`. The file relies on diagnostic symbols such as `Other`, `io_error_new`, `io_errorkind`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `io_other_error`. It reports through `IO_OTHER_ERROR`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint` and continued availability of the diagnostic symbols `Other`, `io_error_new`, `io_errorkind`.
