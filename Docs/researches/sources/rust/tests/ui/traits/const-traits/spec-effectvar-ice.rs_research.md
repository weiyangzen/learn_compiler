# Research: sources/rust/tests/ui/traits/const-traits/spec-effectvar-ice.rs
## Purpose
This Rust UI test exercises const trait semantics, regression coverage in `sources/rust/tests/ui/traits/const-traits/spec-effectvar-ice.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `min_specialization`, `const_trait_impl`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Fixes #119830

## Important APIs/Data Structures
- Line 6: `trait Specialize`.
- Line 8: `trait Foo`.
- Line 10: `const Foo`.
- Line 13: `const Foo`.
- Line 13: `const Specialize`.
- Line 19: `fn main`.
- Line 10: `impl <T> const Foo for T`.
- Line 13: `impl <T> const Foo for T where T: const Specialize`.
- Line 19: associated or free item `main`.
- Feature gates under test: `min_specialization`, `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 19, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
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

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 11: error: const `impl` for trait `Foo` which is not `const``.
- Diagnostic sample: `Line 14: error: const `impl` for trait `Foo` which is not `const``.
- Diagnostic sample: `Line 15: error: `const` can only be applied to `const` traits`.
- Diagnostic sample: `Line 16: error: specialization impl does not specialize any associated items`.
- Diagnostic sample: `Line 17: error: cannot specialize on trait `Specialize``.
