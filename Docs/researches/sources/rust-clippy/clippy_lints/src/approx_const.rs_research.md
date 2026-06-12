# Research: sources/rust-clippy/clippy_lints/src/approx_const.rs

## Purpose
This file implements `APPROX_CONSTANT`, warning on floating literals that approximate standard floating-point constants.

## Important APIs/data structures
`KNOWN_CONSTS` maps `f64` values to constant names, minimum digit thresholds, and optional MSRV gates. `ApproxConstant` stores `Msrv` from config. Helpers `check_known_consts`, `count_digits_after_dot`, and `is_approx_const` perform matching.

## Control flow
`check_lit` inspects float literals, chooses a module label from the suffix or `f{32, 64}` for unsuffixed floats, parses the literal as `f64`, scans known constants, gates by MSRV, and emits help to use the constant directly.

## Dependencies
It depends on rustc AST literal kinds, HIR literals, `RustcVersion`, `std::f64::consts`, and Clippy MSRV utilities.

## Integration points
The late lint pass sees typed literals in HIR and reports against literal spans.

## Risks
String formatting and precision heuristics can miss unusual numeric forms or produce edge false positives. f16/f128 support is intentionally noted as incomplete.

## Test/build signals
UI tests should cover suffixed/unsuffixed floats, precision thresholds, truncated constants, and MSRV-gated constants.
