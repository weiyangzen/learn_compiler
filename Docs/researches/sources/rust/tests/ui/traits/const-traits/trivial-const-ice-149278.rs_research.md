# Research: sources/rust/tests/ui/traits/const-traits/trivial-const-ice-149278.rs
## Purpose
This Rust UI test exercises const trait semantics, regression coverage in `sources/rust/tests/ui/traits/const-traits/trivial-const-ice-149278.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 1: `trait Trait2`.
- Line 4: `const FOO`.
- Line 7: `type Assoc`.
- Line 7: `type aliases`.
- Line 11: `fn main`.
- Line 3: `impl Trait2 for ()`.
- Line 4: associated or free item `FOO`.
- Line 7: associated or free item `Assoc`.
- Line 11: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 11, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 3 total.
- Diagnostic sample: `Line 5: const `FOO` is not a member of trait `Trait2``.
- Diagnostic sample: `Line 6: item does not constrain `Assoc::{opaque#0}``.
- Diagnostic sample: `Line 7: `impl Trait` in type aliases is unstable`.
