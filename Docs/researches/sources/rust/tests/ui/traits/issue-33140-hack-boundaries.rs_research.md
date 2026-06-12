# Research: sources/rust/tests/ui/traits/issue-33140-hack-boundaries.rs
## Purpose
This Rust UI test exercises regression coverage in `sources/rust/tests/ui/traits/issue-33140-hack-boundaries.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Check that the issue #33140 hack does not allow unintended things.

## Important APIs/Data Structures
- Line 6: `trait Trait0`.
- Line 13: `trait Trait1`.
- Line 14: `fn my_fn`.
- Line 22: `trait Trait2`.
- Line 28: `type parameter`.
- Line 29: `trait Trait3`.
- Line 35: `trait object`.
- Line 36: `trait Trait4a`.
- Line 42: `trait object`.
- Line 43: `trait Trait4b`.
- Line 49: `trait object`.
- Line 50: `trait Trait4c`.
- Line 57: `trait Trait4d`.
- Line 64: `trait Trait5`.
- Line 70: `fn main`.
- Line 8: `impl Trait0 for dyn Send`.
- Line 9: `impl Trait0 for dyn Send`.
- Line 17: `impl Trait1 for dyn Send`.
- Line 18: `impl Trait1 for dyn Send`.
- Line 24: `impl Trait2 for dyn Send`.
- Line 25: `impl !Trait2 for dyn Send`.
- Line 31: `impl Trait3<dyn Sync> for dyn Send`.
- Line 32: `impl Trait3<dyn Sync> for dyn Send`.
- Line 38: `impl <T: ?Sized> Trait4a for T`.
- Line 39: `impl Trait4a for dyn Send`.
- Line 45: `impl Trait4b for ()`.
- Line 46: `impl Trait4b for ()`.
- 6 additional impl headers are present in the source.
- Line 14: associated or free item `my_fn`.
- Line 70: associated or free item `main`.
- Feature gates under test: `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 70, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 9 total.
- Diagnostic sample: `Line 10: : E0119`.
- Diagnostic sample: `Line 19: E0119`.
- Diagnostic sample: `Line 26: E0751`.
- Diagnostic sample: `Line 33: E0119`.
- Diagnostic sample: `Line 40: E0119`.
- Diagnostic sample: `Line 47: E0119`.
- Diagnostic sample: `Line 54: E0119`.
- Diagnostic sample: `Line 61: E0119`.
