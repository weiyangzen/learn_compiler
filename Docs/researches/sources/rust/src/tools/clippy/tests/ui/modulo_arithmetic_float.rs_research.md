# Research: sources/rust/src/tools/clippy/tests/ui/modulo_arithmetic_float.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `modulo_arithmetic` lint through focused positive and negative UI cases for modulo arithmetic behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/modulo_arithmetic_float.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 72 lines and 16 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `modulo_arithmetic`, `no_effect`, `unnecessary_operation`, `modulo_one`.
- Crate attributes/directives: `feature(f128); feature(f16); warn(clippy::modulo_arithmetic); allow(clippy::no_effect, clippy::unnecessary_operation, clippy::modulo_one)`.
- Local definitions: fn `main`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `16` `//~` marker(s), so source order matters.

## Dependencies
- requires feature gates: f128, f16.

## Integration Points
- Integrated as a Clippy UI fixture for `modulo_arithmetic`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/modulo_arithmetic_float.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `modulo_arithmetic` diagnostics at 16 annotated location(s).
