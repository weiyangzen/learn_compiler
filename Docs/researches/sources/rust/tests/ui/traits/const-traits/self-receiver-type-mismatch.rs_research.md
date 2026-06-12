# Research: sources/rust/tests/ui/traits/const-traits/self-receiver-type-mismatch.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/self-receiver-type-mismatch.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: ! Regression test for https://github.com/rust-lang/rust/issues/112623.

## Important APIs/Data Structures
- Line 2: `const evaluator`.
- Line 3: `trait impl`.
- Line 3: `type from`.
- Line 7: `const trait`.
- Line 8: `fn trigger`.
- Line 11: `struct Cls`.
- Line 13: `const Func`.
- Line 14: `fn trigger`.
- Line 20: `enum Bug`.
- Line 24: `fn main`.
- Line 13: `impl const Func for Cls`.
- Line 7: associated or free item `trait`.
- Line 8: associated or free item `trigger`.
- Line 14: associated or free item `trigger`.
- Line 24: associated or free item `main`.
- Feature gates under test: `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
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
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 15: method `trigger` has 2 parameters but the declaration in trait `Func::trigger` has 1`.
