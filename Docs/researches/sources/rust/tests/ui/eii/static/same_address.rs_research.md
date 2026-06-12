# Research: sources/rust/tests/ui/eii/static/same_address.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `same_address.rs` (same address).

## Important APIs/Data Structures
- Functions/methods: `main`.
- Constants/statics: `static HELLO`, `static HELLO_IMPL`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `hello`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!(`.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`, `check-run-results`, `ignore-backends: gcc`, `ignore-windows`.
- A successful compile and run is the main pass signal.
- `check-run-results` means stdout/stderr from execution is checked by compiletest.
- Ignore directives constrain the valid targets or backends for this test.
- The source has 21 line(s), so review should focus on the local regression rather than broad project behavior.
