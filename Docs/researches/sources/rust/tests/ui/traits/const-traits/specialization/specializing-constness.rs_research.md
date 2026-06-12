# Research: sources/rust/tests/ui/traits/const-traits/specialization/specializing-constness.rs
## Purpose
This Rust UI test exercises const trait semantics, const-aware specialization in `sources/rust/tests/ui/traits/const-traits/specialization/specializing-constness.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`, `min_specialization`, `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 4: `const trait`.
- Line 6: `const Sup`.
- Line 8: `const trait`.
- Line 9: `fn a`.
- Line 12: `const trait`.
- Line 14: `const A`.
- Line 15: `fn a`.
- Line 22: `fn a`.
- Line 27: `fn main`.
- Line 6: `impl const Sup for ()`.
- Line 14: `impl <T: [const] Spec> const A for T`.
- Line 20: `impl <T: Spec + Sup> A for T`.
- Line 9: associated or free item `a`.
- Line 15: associated or free item `a`.
- Line 22: associated or free item `a`.
- Line 27: associated or free item `main`.
- Feature gates under test: `const_trait_impl`, `min_specialization`, `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 27, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Specialization ordering and constness interactions are fragile because overlap checks and default item inheritance must agree.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 21: conflicting implementations of trait `A``.
