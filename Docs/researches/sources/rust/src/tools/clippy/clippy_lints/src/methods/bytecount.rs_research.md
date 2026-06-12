# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/bytecount.rs

## Purpose
Finds byte-slice iterator filters followed by `count` that can use the faster `bytecount::count` helper when the optional crate is available.

## Important APIs/Data Structures
`check` examines iterator chains over bytes and the counted byte predicate.

## Control Flow
It recognizes `.iter().filter(|&&b| b == value).count()`-style shapes, extracts the byte needle, and suggests the specialized count call.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
