# Research: sources/rust-clippy/clippy_lints/src/methods/iterator_step_by_zero.rs

## Purpose
`iterator_step_by_zero.rs` detects `step_by(0)`, which panics at runtime. The file is part of Clippy's `methods` lint area and reports through `ITERATOR_STEP_BY_ZERO`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint`.

## Control Flow
The control path starts from `check`, then layers guards for constant evaluation. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: evaluates literal or local constant arguments before linting.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Iterator`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iterator_step_by_zero`. It reports through `ITERATOR_STEP_BY_ZERO`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
Constant-evaluation based matches only cover values rustc can evaluate in this local context.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Const-eval tests should include literal values, local constants, and nonconstant expressions. Build signals are successful resolution of `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Iterator`.
