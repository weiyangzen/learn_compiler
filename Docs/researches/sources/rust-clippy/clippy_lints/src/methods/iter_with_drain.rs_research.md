# Research: sources/rust-clippy/clippy_lints/src/methods/iter_with_drain.rs

## Purpose
`iter_with_drain.rs` detects full-range `drain(..)` used for iteration and suggests `into_iter` when appropriate. The file is part of Clippy's `methods` lint area and reports through `ITER_WITH_DRAIN`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MaybeIncorrect`.

## Control Flow
The control path starts from `check`, then layers guards for path and associated-item resolution, type-checking results, and conservative applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: emits a direct replacement suggestion when spans and snippets are reliable, and downgrades rewrites where semantics or inference may change.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Vec`, `VecDeque`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_with_drain`. It reports through `ITER_WITH_DRAIN`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Vec`, `VecDeque`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Vec`, `VecDeque`.
