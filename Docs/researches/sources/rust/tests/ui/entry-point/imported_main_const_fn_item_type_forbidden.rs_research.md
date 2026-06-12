# Research: sources/rust/tests/ui/entry-point/imported_main_const_fn_item_type_forbidden.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `imported_main_const_fn_item_type_forbidden.rs` (imported main const fn item type forbidden). It carries expected diagnostics such as `ERROR `main` function not found in crate`.

## Important APIs/Data Structures
- Types/traits/unions: `MainFn`.
- Functions/methods: `bar`, `def`.
- Constants/statics: `const fn`, `const BAR`.
- Feature gates: `type_alias_impl_trait`.
- Attributes/directives in code: `define_opaque`.
- Expected diagnostics: `ERROR `main` function not found in crate`.

## Control Flow
- The flow is organized through helper functions such as `bar`, `def`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `foo::BAR as main`.
- requires feature gates `type_alias_impl_trait`.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 14 line(s), so review should focus on the local regression rather than broad project behavior.
