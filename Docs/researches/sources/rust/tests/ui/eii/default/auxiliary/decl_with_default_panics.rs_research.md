# Research: sources/rust/tests/ui/eii/default/auxiliary/decl_with_default_panics.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `decl_with_default_panics.rs` (decl with default panics).

## Important APIs/Data Structures
- Functions/methods: `decl1`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `#![crate_type]`.

## Control Flow
- The flow is organized through helper functions such as `decl1`, with compiletest invoking the crate as directed by the header annotations.
- Runtime validation includes assertions or panics such as `panic!("{}", x)`.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `needs-unwind`, `exec-env:RUST_BACKTRACE=1`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 9 line(s), so review should focus on the local regression rather than broad project behavior.
