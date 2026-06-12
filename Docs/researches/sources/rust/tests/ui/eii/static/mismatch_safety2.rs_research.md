# Research: sources/rust/tests/ui/eii/static/mismatch_safety2.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `mismatch_safety2.rs` (mismatch safety2). It carries expected diagnostics such as `ERROR static items cannot be declared with `unsafe` safety qualifier outside of `extern` block`.

## Important APIs/Data Structures
- Functions/methods: `main`.
- Constants/statics: `static HELLO`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `hello`.
- Expected diagnostics: `ERROR static items cannot be declared with `unsafe` safety qualifier outside of `extern` block`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.
- The file contains 2 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `ignore-backends: gcc`, `ignore-windows`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- Ignore directives constrain the valid targets or backends for this test.
- The source has 21 line(s), so review should focus on the local regression rather than broad project behavior.
