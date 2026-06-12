# Research: sources/rust/tests/ui/eii/default/auxiliary/impl1.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `impl1.rs` (impl1). It carries expected diagnostics such as `ERROR multiple implementations of `#[eii1]``.

## Important APIs/Data Structures
- Functions/methods: `other`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `unsafe`, `#![crate_type]`.
- Expected diagnostics: `ERROR multiple implementations of `#[eii1]``.

## Control Flow
- The flow is organized through helper functions such as `other`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.
- The file contains 1 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- declares extern crates `decl_with_default`.
- compiletest auxiliary directives: `aux-build: decl_with_default.rs`.
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build: decl_with_default.rs`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 11 line(s), so review should focus on the local regression rather than broad project behavior.
