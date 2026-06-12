# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/is_digit_ascii_radix.rs

## Purpose
Warns when `char::is_digit(10)` or ASCII radices are used where ASCII-specific helpers are clearer.

## Important APIs/Data Structures
`check` inspects `is_digit` method calls and radix literals.

## Control Flow
It detects constant radix values for decimal/hex ASCII cases and suggests `is_ascii_digit` or related ASCII predicates.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
