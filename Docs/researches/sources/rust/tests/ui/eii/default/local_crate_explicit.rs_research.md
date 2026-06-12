# Research: sources/rust/tests/ui/eii/default/local_crate_explicit.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `local_crate_explicit.rs` (local crate explicit). It carries expected diagnostics such as `WARN function `decl1` is never used`.

## Important APIs/Data Structures
- Functions/methods: `decl1`, `decl2`, `main`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `eii1`.
- Expected diagnostics: `WARN function `decl1` is never used`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`, `check-run-results`, `ignore-backends: gcc`, `ignore-windows`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- `check-run-results` means stdout/stderr from execution is checked by compiletest.
- Ignore directives constrain the valid targets or backends for this test.
- The source has 23 line(s), so review should focus on the local regression rather than broad project behavior.
