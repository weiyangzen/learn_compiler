# Research: sources/rust-clippy/clippy_lints/src/manual_ilog2.rs

## Purpose
Implements `MANUAL_ILOG2`, detecting manual integer base-2 logarithm forms and suggesting `.ilog2()`.

## Important APIs/Data Structures
`ManualIlog2` stores MSRV. `emit` builds the diagnostic suggestion from the receiver expression.

## Control Flow
`check_expr` skips external macros, then matches either `BIT_WIDTH - 1 - x.leading_zeros()` for unsigned integers or `x.ilog(2)` for integral receivers. Signed leading-zero formulas are skipped because non-positive `ilog2` would panic and may not be equivalent. The first pattern is MSRV-gated by `ILOG2`; the second assumes `ilog` and `ilog2` availability coincide.

## Dependencies
Uses HIR binary/method call matching, literal integer inspection, type bit-width queries, proc-macro detection, MSRV, and context-aware snippets.

## Integration Points
Standalone late lint over expressions. It integrates with Rust integer type metadata to compute expected bit width.

## Risks
Only direct constants and simple method calls are recognized. Signed formulas are deliberately ignored to avoid semantic changes.

## Test/Build Signals
Tests should cover unsigned widths, wrong constants, signed suppression, `ilog(2)`, macro suppression, MSRV gating, and snippet parenthesization.
