# Research: sources/rust/tests/ui/eii/duplicate/auxiliary/decl.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `decl.rs` (decl).

## Important APIs/Data Structures
- Functions/methods: `decl1`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `#![crate_type]`.

## Control Flow
- The flow is organized through helper functions such as `decl1`, with compiletest invoking the crate as directed by the header annotations.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Compiletest directives visible in the source: `no-prefer-dynamic`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 6 line(s), so review should focus on the local regression rather than broad project behavior.
