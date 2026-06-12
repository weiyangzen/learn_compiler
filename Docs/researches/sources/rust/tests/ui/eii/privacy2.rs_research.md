# Research: sources/rust/tests/ui/eii/privacy2.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `privacy2.rs` (privacy2). It carries expected diagnostics such as `ERROR `#[eii2]` required, but not found`, `ERROR `#[eii3]` required, but not found`, `ERROR cannot find `eii3` in `codegen``, plus 1 more.

## Important APIs/Data Structures
- Functions/methods: `eii1_impl`, `eii3_impl`, `main`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `codegen::eii1`, `codegen::eii3`.
- Expected diagnostics: `ERROR `#[eii2]` required, but not found`, `ERROR `#[eii3]` required, but not found`, `ERROR cannot find `eii3` in `codegen``, `ERROR function `decl1` is private`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 4 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `other_crate_privacy2`.
- compiletest auxiliary directives: `aux-build:other_crate_privacy2.rs`.
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build:other_crate_privacy2.rs`.
- Expected diagnostics are part of the pass condition: 4 marker(s) are present.
- The source has 27 line(s), so review should focus on the local regression rather than broad project behavior.
