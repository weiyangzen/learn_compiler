# Research: sources/rust/tests/ui/traits/const-traits/variance.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/variance.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`, `const_trait_impl`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 5: `const trait`.
- Line 7: `const Foo`.
- Line 9: `fn foo`.
- Line 9: `const Foo`.
- Line 12: `fn main`.
- Line 7: `impl const Foo for ()`.
- Line 5: associated or free item `trait`.
- Line 9: associated or free item `foo`.
- Line 12: associated or free item `main`.
- Feature gates under test: `rustc_attrs`, `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 12, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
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
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 10: ['a: *]`.
