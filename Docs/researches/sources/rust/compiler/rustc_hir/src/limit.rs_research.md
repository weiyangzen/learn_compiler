# Research: sources/rust/compiler/rustc_hir/src/limit.rs

## Purpose
Provides a small newtype, `Limit`, for compiler recursion and size limits so comparisons and diagnostics use consistent semantics.

## Important APIs/Data Structures
- `Limit(pub usize)` wraps a raw `usize`.
- `Limit::new`, `Limit::unlimited`, and `Limit::value_within_limit` construct and compare limits.
- Implements `From<usize>`, `Display`, `Div<usize>`, `Mul<usize>`, and `IntoDiagArg`.

## Control Flow
`value_within_limit` returns `value <= self.0`, preserving a single comparison convention across the compiler. Arithmetic implementations produce new `Limit` values by direct integer division or multiplication.

## Dependencies
Uses standard formatting and arithmetic traits. Diagnostic integration depends on `rustc_error_messages::{DiagArgValue, IntoDiagArg}`. Derives encoding, decoding, and stable hashing via `rustc_macros`.

## Integration Points
Used by compiler queries and checks that enforce recursion limits, including autoderef recursion handling. `IntoDiagArg` allows `Limit` to be inserted into structured diagnostics without ad hoc formatting.

## Risks
`Mul` and `Div` are unchecked `usize` operations, so overflow or divide-by-zero behavior follows Rust build settings and caller responsibility. `unlimited` maps to `usize::MAX`, which can still overflow if multiplied. Changing the inclusive comparison would affect ICE-prevention behavior noted in the file comments.

## Test/Build Signals
No direct tests in this file. Indirect signals include recursion-limit diagnostics and any code that formats suggested limits.
