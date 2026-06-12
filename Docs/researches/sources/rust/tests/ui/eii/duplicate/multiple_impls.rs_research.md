# Research: sources/rust/tests/ui/eii/duplicate/multiple_impls.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `multiple_impls.rs` (multiple impls).

## Important APIs/Data Structures
- Functions/methods: `a`, `b`, `implementation`, `main`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `a`, `b`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`, `check-run-results`, `ignore-backends: gcc`, `ignore-windows`.
- A successful compile and run is the main pass signal.
- `check-run-results` means stdout/stderr from execution is checked by compiletest.
- Ignore directives constrain the valid targets or backends for this test.
- The source has 25 line(s), so review should focus on the local regression rather than broad project behavior.
