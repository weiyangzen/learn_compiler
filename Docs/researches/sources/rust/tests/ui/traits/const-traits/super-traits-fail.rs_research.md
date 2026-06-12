# Research: sources/rust/tests/ui/traits/const-traits/super-traits-fail.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/super-traits-fail.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 5: `const trait`.
- Line 6: `fn a`.
- Line 8: `const trait`.
- Line 10: `struct S`.
- Line 12: `fn a`.
- Line 15: `const Bar`.
- Line 16: `trait bound`.
- Line 18: `fn main`.
- Line 11: `impl Foo for S`.
- Line 15: `impl const Bar for S`.
- Line 5: associated or free item `trait`.
- Line 6: associated or free item `a`.
- Line 8: associated or free item `trait`.
- Line 12: associated or free item `a`.
- Line 18: associated or free item `main`.
- Feature gates under test: `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 18, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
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
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 16: the trait bound`.
