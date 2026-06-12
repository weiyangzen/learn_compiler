# Research: sources/rust-clippy/clippy_lints/src/methods/iter_skip_zero.rs

## Purpose
`iter_skip_zero.rs` detects useless `.skip(0)` calls. The file is part of Clippy's `methods` lint area and reports through `ITER_SKIP_ZERO`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MaybeIncorrect`.

## Control Flow
The control path starts from `check`, then layers guards for constant evaluation, macro-expansion filtering, and conservative applicability. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: evaluates literal or local constant arguments before linting, builds richer diagnostics with notes, help, or multipart suggestions, downgrades rewrites where semantics or inference may change, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super`. The file relies on diagnostic symbols such as `Iterator`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_skip_zero`. It reports through `ITER_SKIP_ZERO`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
Some suggestions are intentionally downgraded because the rewrite can affect type inference, ownership, mutability, side effects, formatting, or API availability. Macro-origin spans are filtered or treated conservatively because source edits may not map to user code. Constant-evaluation based matches only cover values rustc can evaluate in this local context.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Const-eval tests should include literal values, local constants, and nonconstant expressions. Build signals are successful resolution of `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `rustc_span`, `super` and continued availability of the diagnostic symbols `Iterator`.
