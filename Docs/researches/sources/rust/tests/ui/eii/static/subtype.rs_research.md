# Research: sources/rust/tests/ui/eii/static/subtype.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `subtype.rs` (subtype).

## Important APIs/Data Structures
- Functions/methods: `main`.
- Constants/statics: `static HELLO`, `static HELLO_IMPL`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `hello`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- imports `std::ptr`.
- requires feature gates `extern_item_impls`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `check-pass`, `ignore-backends: gcc`, `ignore-windows`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- Ignore directives constrain the valid targets or backends for this test.
- The source has 18 line(s), so review should focus on the local regression rather than broad project behavior.
