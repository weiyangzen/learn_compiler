# Research: sources/rust/tests/ui/eii/shadow_builtin.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `shadow_builtin.rs` (shadow builtin). It carries expected diagnostics such as `ERROR `#[inline]` required, but not found`, `ERROR `inline` is ambiguous`.

## Important APIs/Data Structures
- Functions/methods: `test`, `test_impl`, `main`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `inline`.
- Expected diagnostics: `ERROR `#[inline]` required, but not found`, `ERROR `inline` is ambiguous`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `ignore-backends: gcc`, `ignore-windows`.
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- Ignore directives constrain the valid targets or backends for this test.
- The source has 17 line(s), so review should focus on the local regression rather than broad project behavior.
