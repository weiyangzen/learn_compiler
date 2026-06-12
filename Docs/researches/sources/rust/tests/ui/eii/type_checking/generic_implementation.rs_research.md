# Research: sources/rust/tests/ui/eii/type_checking/generic_implementation.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `generic_implementation.rs` (generic implementation). It carries expected diagnostics such as `ERROR `foo_impl` cannot have generic parameters other than lifetimes`.

## Important APIs/Data Structures
- Functions/methods: `foo`, `foo_impl`, `main`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`, `foo`.
- Expected diagnostics: `ERROR `foo_impl` cannot have generic parameters other than lifetimes`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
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
- Compiletest directives visible in the source: `check-fail`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 13 line(s), so review should focus on the local regression rather than broad project behavior.
