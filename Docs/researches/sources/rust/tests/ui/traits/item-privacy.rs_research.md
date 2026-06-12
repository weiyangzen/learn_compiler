# Research: sources/rust/tests/ui/traits/item-privacy.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/item-privacy.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `associated_type_defaults`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: A is private

## Important APIs/Data Structures
- Line 4: `struct S`.
- Line 7: `trait A`.
- Line 8: `fn a`.
- Line 11: `trait B`.
- Line 12: `fn b`.
- Line 15: `trait C`.
- Line 16: `fn c`.
- Line 25: `trait A`.
- Line 26: `const A`.
- Line 29: `trait B`.
- Line 30: `const B`.
- Line 33: `trait C`.
- Line 34: `const C`.
- Line 43: `trait A`.
- Line 44: `type A`.
- Line 47: `trait B`.
- Line 48: `type B`.
- Line 51: `trait C`.
- 9 additional named declarations are present in the source.
- Line 19: `impl A for crate::S`.
- Line 20: `impl B for crate::S`.
- Line 21: `impl C for crate::S`.
- Line 37: `impl A for crate::S`.
- Line 38: `impl B for crate::S`.
- Line 39: `impl C for crate::S`.
- Line 55: `impl A for crate::S`.
- Line 56: `impl B for crate::S`.
- Line 57: `impl C for crate::S`.
- Line 8: associated or free item `a`.
- Line 12: associated or free item `b`.
- Line 16: associated or free item `c`.
- Line 26: associated or free item `A`.
- Line 30: associated or free item `B`.
- Line 34: associated or free item `C`.
- Line 44: associated or free item `A`.
- Line 48: associated or free item `B`.
- Line 52: associated or free item `C`.
- Line 60: associated or free item `check_method`.
- Feature gates under test: `associated_type_defaults`.

## Control Flow
- Execution or type checking enters `main` at line 136, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `method::C` into the test namespace.
- Imports `assoc_const::C` into the test namespace.
- Imports `assoc_ty::C` into the test namespace.
- Declares module `method`, either inline or as a sibling fixture module.
- Declares module `assoc_const`, either inline or as a sibling fixture module.
- Declares module `assoc_ty`, either inline or as a sibling fixture module.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ edition:2015`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 15 total.
- Diagnostic sample: `Line 68: no method named `a` found`.
- Diagnostic sample: `Line 69: no method named `b` found`.
- Diagnostic sample: `Line 73: method `a` is private`.
- Diagnostic sample: `Line 80: no associated function or constant named `a` found`.
- Diagnostic sample: `Line 82: no associated function or constant named `b` found`.
- Diagnostic sample: `Line 85: method `a` is private`.
- Diagnostic sample: `Line 98: no associated function or constant named `A` found`.
- Diagnostic sample: `Line 99: no associated function or constant named `B` found`.
