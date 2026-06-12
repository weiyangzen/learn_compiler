# Research: sources/rust/tests/ui/traits/negative-impls/negative-specializes-positive-item.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/negative-specializes-positive-item.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `specialization`, `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Negative impl for u32 cannot "specialize" the base impl.

## Important APIs/Data Structures
- Line 5: `trait MyTrait`.
- Line 6: `fn foo`.
- Line 9: `fn foo`.
- Line 13: `fn main`.
- Line 8: `impl <T> MyTrait for T`.
- Line 11: `impl !MyTrait for u32`.
- Line 6: associated or free item `foo`.
- Line 9: associated or free item `foo`.
- Line 13: associated or free item `main`.
- Feature gates under test: `specialization`, `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 13, where the fixture instantiates the relevant obligations.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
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

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 11: E0751`.
