# Research: sources/rust/tests/ui/eii/attribute_targets.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `attribute_targets.rs` (attribute targets). It carries expected diagnostics such as `ERROR `#[foo]` is only valid on functions`, `ERROR `#[eii]` is only valid on functions`.

## Important APIs/Data Structures
- Types/traits/unions: `Foo`, `Bar`.
- Functions/methods: `foo`, `foo_impl`, `main`.
- Macros: `foo_impl`.
- Constants/statics: `const A`.
- Impl blocks of interest: `Foo`, `Bar for Foo`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `foo`.
- Expected diagnostics: `ERROR `#[foo]` is only valid on functions`, `ERROR `#[eii]` is only valid on functions`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 63 line(s), so review should focus on the local regression rather than broad project behavior.
