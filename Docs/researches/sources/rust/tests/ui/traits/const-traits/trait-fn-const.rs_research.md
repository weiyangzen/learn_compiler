# Research: sources/rust/tests/ui/traits/const-traits/trait-fn-const.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/trait-fn-const.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Regression test for issue #113378.

## Important APIs/Data Structures
- Line 4: `const trait`.
- Line 5: `const fn`.
- Line 8: `const Trait`.
- Line 9: `const fn`.
- Line 9: `trait impls`.
- Line 13: `const fn`.
- Line 13: `trait impls`.
- Line 16: `trait NonConst`.
- Line 17: `const fn`.
- Line 20: `fn main`.
- Line 8: `impl const Trait for ()`.
- Line 12: `impl Trait for u32`.
- Line 4: associated or free item `trait`.
- Line 5: associated or free item `fun`.
- Line 9: associated or free item `fun`.
- Line 13: associated or free item `fun`.
- Line 17: associated or free item `fun`.
- Line 20: associated or free item `main`.
- Feature gates under test: `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 20, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 4 total.
- Diagnostic sample: `Line 5: functions in traits cannot be declared const`.
- Diagnostic sample: `Line 9: functions in trait impls cannot be declared const`.
- Diagnostic sample: `Line 13: functions in trait impls cannot be declared const`.
- Diagnostic sample: `Line 17: functions in traits cannot be declared const`.
