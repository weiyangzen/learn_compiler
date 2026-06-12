# Research: sources/rust-clippy/clippy_lints/src/methods/manual_inspect.rs

## Purpose
`manual_inspect.rs` detects `map`/`map_err` closures that side-effect then return the original value and suggests `inspect`. The file is part of Clippy's `methods` lint area and reports through `MANUAL_INSPECT`.

## Important APIs/Data Structures
Entry points: `check`, `check_use`. Local data structures: `UseKind`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`, `MaybeIncorrect`.

## Control Flow
The control path starts from `check`, `check_use`, then layers guards for MSRV gates, closure-body inspection, type-checking results, macro-expansion filtering, HIR expression visiting, and conservative applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, builds richer diagnostics with notes, help, or multipart suggestions, marks mechanically safe rewrites where the source pattern is fully recognized, downgrades rewrites where semantics or inference may change, opens closure bodies and compares parameters, returned expressions, or captures, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `clippy_utils`, `core`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Iterator`, `Option`, `Result`, `map`, `map_err`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `manual_inspect`. It reports through `MANUAL_INSPECT`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, `Option`, `Result`, preventing lookalike user methods from triggering most rewrites. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability. Macro-origin spans are filtered or treated conservatively because source edits may not map to user code. Mutability and borrow interactions are a key risk for the suggested replacements.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `core`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Iterator`, `Option`, `Result`, `map`, `map_err`.
