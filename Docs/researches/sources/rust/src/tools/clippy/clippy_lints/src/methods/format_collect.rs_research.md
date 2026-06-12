# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/format_collect.rs

## Purpose
Detects collecting an iterator of `format!` results into `String`, encouraging direct formatting into a string buffer.

## Important APIs/Data Structures
Helpers include `peel_non_expn_blocks`; `check` inspects collect calls and format macro roots.

## Control Flow
It traces from `collect::<String>()` back through map closures, detects `format!` macro output, and emits a diagnostic about inefficient formatting collection.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
