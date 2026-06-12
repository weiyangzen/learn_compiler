# Research: sources/rust/tests/ui/eii/default/multiple-default-impls.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `multiple-default-impls.rs` (multiple default impls). It carries expected diagnostics such as `ERROR the name `eii1` is defined multiple times`.

## Important APIs/Data Structures
- Functions/methods: `a`, `b`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `#![crate_type]`.
- Expected diagnostics: `ERROR the name `eii1` is defined multiple times`.

## Control Flow
- The flow is organized through helper functions such as `a`, `b`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 18 line(s), so review should focus on the local regression rather than broad project behavior.
