# Research: sources/rust-clippy/clippy_lints/src/methods/bytes_nth.rs

## Purpose
Detects `.bytes().nth(n)` on `str` or `String` and suggests byte-slice access through `.as_bytes()`. It has a special suggestion for immediate `.unwrap()`.

## Important APIs/Data Structures
The entry point is `check`. It receives the expression for `.nth`, the original receiver, and the index argument. It uses `method_call` to inspect the parent expression and type checks for `str` and `String`.

## Control Flow
The function confirms the receiver type is `str` or `String`, collects snippets for the receiver and index, then checks whether the parent is `.unwrap()`. Without unwrap it suggests `.as_bytes().get(n).copied()`; with unwrap it suggests indexing `.as_bytes()[n]`.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, parent-expression lookup, and `MaybeDef`. Rustc HIR/type APIs provide receiver type and parent expression details.

## Integration Points
Called from the methods lint dispatcher for `.bytes().nth(...)` chains under `BYTES_NTH`.

## Risks
The unwrap rewrite preserves panic behavior through indexing, while the non-unwrap rewrite preserves `Option<u8>` through `get().copied()`. Parent detection must avoid rewriting unrelated uses.

## Test/Build Signals
Tests should cover `str`, `String`, references, immediate unwrap, non-unwrap, non-string byte iterators, macro spans, and complex index expressions.
