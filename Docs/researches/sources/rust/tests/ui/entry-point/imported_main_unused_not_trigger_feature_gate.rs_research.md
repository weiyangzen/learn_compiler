# Research: sources/rust/tests/ui/entry-point/imported_main_unused_not_trigger_feature_gate.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `imported_main_unused_not_trigger_feature_gate.rs` (imported main unused not trigger feature gate).

## Important APIs/Data Structures
- Functions/methods: `actual_main`, `something`.
- Feature gates: `rustc_attrs`.
- Attributes/directives in code: `rustc_main`.

## Control Flow
- The flow is organized through helper functions such as `actual_main`, `something`, with compiletest invoking the crate as directed by the header annotations.

## Dependencies
- imports `foo::something as main`.
- requires feature gates `rustc_attrs`.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- Compiletest directives visible in the source: `check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 11 line(s), so review should focus on the local regression rather than broad project behavior.
