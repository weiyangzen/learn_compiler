# Research: sources/rust/src/tools/clippy/clippy_lints/src/as_conversions.rs

## Purpose
This file implements the `AS_CONVERSIONS` restriction lint, which flags every explicit `as` cast.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!(AsConversions => [AS_CONVERSIONS])`. There are no custom data structures beyond the lint pass.

## Control Flow
`LateLintPass::check_expr` matches `ExprKind::Cast`, skips external macro and proc-macro contexts, and emits a diagnostic with a help message recommending a safe wrapper or alternative conversion.

## Dependencies
It depends on `clippy_utils::diagnostics`, `clippy_utils::is_from_proc_macro`, rustc HIR expression kinds, and late lint APIs.

## Integration Points
The lint participates in late HIR linting and complements more precise cast-related Clippy lints by offering a broad policy gate.

## Risks
Because it intentionally lints all `as` conversions, it can be noisy and is best suited for restriction configurations. It does not inspect whether a cast is semantically safe or idiomatic.

## Test/Build Signals
Tests should cover ordinary casts, casts in macro expansions, proc-macro output, and interactions with allowed lint levels. Compilation verifies HIR cast handling remains stable.
