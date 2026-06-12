# Research: sources/rust/tests/ui/eii/ice_contract_attr_on_eii_generated_item.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `ice_contract_attr_on_eii_generated_item.rs` (ice contract attr on eii generated item). It carries expected diagnostics such as `ERROR contract annotations is only supported in functions with bodies`, `ERROR contract annotations can only be used on functions`.

## Important APIs/Data Structures
- Functions/methods: `implementation`.
- Feature gates: `extern_item_impls`, `contracts`.
- Attributes/directives in code: `eii`, `core::contracts::ensures`.
- Expected diagnostics: `ERROR contract annotations is only supported in functions with bodies`, `ERROR contract annotations can only be used on functions`.

## Control Flow
- The flow is organized through helper functions such as `implementation`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- compile flags from the source header: `compile-flags: --crate-type rlib`.
- requires feature gates `extern_item_impls`, `contracts`.
- uses core library APIs directly in the source.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `compile-flags: --crate-type rlib`.
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 11 line(s), so review should focus on the local regression rather than broad project behavior.
