# Research: sources/rust/src/tools/clippy/clippy_lints/src/approx_const.rs

## Purpose
This file implements `APPROX_CONSTANT`, which detects floating-point literals approximating standard mathematical constants.

## Important APIs/Data Structures
`KNOWN_CONSTS` maps constant values to names, minimum significant digits, and optional MSRV requirements. `ApproxConstant` stores the configured `Msrv`. Helpers `count_digits_after_dot` and `is_approx_const` decide whether a literal is sufficiently close or truncated/rounded to a known constant.

## Control Flow
`LateLintPass::check_lit` handles suffixed and unsuffixed float literals, selects the relevant module label (`f16`, `f32`, `f64`, `f128`, or `f{32, 64}`), parses the literal as `f64`, and scans `KNOWN_CONSTS`. On match and MSRV availability, it emits a help diagnostic recommending the standard constant.

## Dependencies
It depends on `clippy_config`, `clippy_utils::diagnostics`, MSRV helpers, rustc AST/HIR literal types, `rustc_span::symbol`, and `std::f64::consts`.

## Integration Points
The lint is registered as a late pass with `impl_lint_pass!` and is driven by Clippy's MSRV configuration.

## Risks
String-based numeric comparison can be subtle for suffixes, precision, and formatting. Unsuffixed literals are reported generically. Constants behind MSRV gates must stay aligned with standard library stabilization.

## Test/Build Signals
Tests should cover rounded, truncated, too-short, suffixed, unsuffixed, and MSRV-gated constants. Compilation catches changes in float literal and rustc version APIs.
