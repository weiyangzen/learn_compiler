# Research: sources/rust/tests/ui/eii/duplicate/auxiliary/impl2.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `impl2.rs` (impl2).

## Important APIs/Data Structures
- Functions/methods: `other`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `unsafe`, `#![crate_type]`.

## Control Flow
- The flow is organized through helper functions such as `other`, with compiletest invoking the crate as directed by the header annotations.
- The file contains 1 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- declares extern crates `decl`.
- compiletest auxiliary directives: `aux-build: decl.rs`.
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build: decl.rs`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 11 line(s), so review should focus on the local regression rather than broad project behavior.
