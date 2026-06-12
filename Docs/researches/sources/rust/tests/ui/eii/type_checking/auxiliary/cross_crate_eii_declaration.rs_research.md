# Research: sources/rust/tests/ui/eii/type_checking/auxiliary/cross_crate_eii_declaration.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `cross_crate_eii_declaration.rs` (cross crate eii declaration).

## Important APIs/Data Structures
- Macros: `foo`.
- Feature gates: `extern_item_impls`, `decl_macro`, `rustc_attrs`, `eii_internals`.
- Attributes/directives in code: `eii_declaration`, `rustc_builtin_macro`, `#![crate_type]`.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.
- The file contains 1 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- requires feature gates `extern_item_impls`, `decl_macro`, `rustc_attrs`, `eii_internals`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `no-prefer-dynamic`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 14 line(s), so review should focus on the local regression rather than broad project behavior.
