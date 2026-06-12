# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/flat_map_option.rs

## Purpose
Warns when `flat_map` is used with `Option`-returning logic where `filter_map` communicates intent better.

## Important APIs/Data Structures
`check` inspects closure return type and adapter method.

## Control Flow
It detects `flat_map` over an `Option` result, confirms iterator semantics, and suggests `filter_map`.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
