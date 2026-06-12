# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/filetype_is_file.rs

## Purpose
Warns about `metadata.file_type().is_file()` chains that can use `metadata.is_file()` directly.

## Important APIs/Data Structures
`check` inspects `is_file` method calls and their receiver chain.

## Control Flow
It recognizes `.file_type().is_file()` on filesystem metadata, checks parent context, and suggests removing the intermediate `file_type()` call.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
