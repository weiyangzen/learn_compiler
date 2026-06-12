# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_ilog2.rs

## Purpose
Detects manual integer base-2 logarithm expressions and suggests `.ilog2()`.

## Important APIs/Data Structures
`MANUAL_ILOG2` is implemented by `ManualIlog2 { msrv }`. The pass recognizes two forms: `BIT_WIDTH - 1 - n.leading_zeros()` for unsigned integers and `n.ilog(2)`. The helper `emit` builds the final diagnostic and suggestion.

## Control Flow
`check_expr` ignores external macro spans. For subtraction, it requires a literal left side equal to the unsigned receiver's bit width minus one and a right-side `leading_zeros()` call. Signed integers are rejected because `ilog2` panics on non-positive values. For method calls, it recognizes integral receivers calling `ilog(2)`. Both paths emit `receiver.ilog2()`, with an MSRV gate for the `leading_zeros` form.

## Dependencies
Uses `clippy_config::Conf`, `clippy_utils::msrvs`, `is_from_proc_macro`, HIR expression matching, integer literal parsing via `Pu128`, and type-kind checks from `rustc_middle::ty`.

## Integration Points
The lint participates as a late expression lint and uses Clippy's MSRV table for `ILOG2`. The direct `ilog(2)` case assumes `ilog` and `ilog2` stabilized together.

## Risks
The recognizer is conservative and only handles the exact arithmetic layout. It avoids signed-leading-zero suggestions to preserve panic behavior. Macro context and proc macro checks reduce false positives but may miss generated code that is otherwise safe.

## Test/Build Signals
Tests should cover every unsigned integer width, signed integer non-lints, `ilog(2)`, non-2 bases, macro/proc-macro cases, MSRV boundaries, and snippet applicability.
