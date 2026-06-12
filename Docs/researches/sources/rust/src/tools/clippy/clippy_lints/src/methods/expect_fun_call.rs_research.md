# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/expect_fun_call.rs

## Purpose
Warns when `expect` receives a freshly allocated formatting/function-call message that should be lazy or a literal.

## Important APIs/Data Structures
`check` plus helpers `get_arg_root` and `contains_call` inspect the expect argument expression.

## Control Flow
It peels formatting macros and blocks, detects calls or allocation inside the message argument, and suggests `unwrap_or_else`/`panic!`-style lazy construction where appropriate.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
