# Research: sources/rust/tests/ui/eii/static/auxiliary/cross_crate_decl.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `cross_crate_decl.rs` (cross crate decl).

## Important APIs/Data Structures
- Constants/statics: `static DECL1`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `#![crate_type]`.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `no-prefer-dynamic`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 6 line(s), so review should focus on the local regression rather than broad project behavior.
