# Research: sources/rust/tests/ui/traits/negative-bounds/simple.rs
## Purpose
This Rust UI test exercises negative bound diagnostics in `sources/rust/tests/ui/traits/negative-bounds/simple.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_bounds`, `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 3: `fn not_copy`.
- Line 5: `fn neg_param_env`.
- Line 9: `fn pos_param_env`.
- Line 11: `trait bound`.
- Line 14: `fn unknown`.
- Line 16: `trait bound`.
- Line 19: `struct NotCopyable`.
- Line 22: `fn neg_impl`.
- Line 27: `struct Copyable`.
- Line 29: `fn pos_impl`.
- Line 31: `trait bound`.
- Line 34: `struct NotNecessarilyCopyable`.
- Line 36: `fn unknown_impl`.
- Line 38: `trait bound`.
- Line 41: `fn main`.
- Line 20: `impl !Copy for NotCopyable`.
- Line 3: associated or free item `not_copy`.
- Line 5: associated or free item `neg_param_env`.
- Line 9: associated or free item `pos_param_env`.
- Line 14: associated or free item `unknown`.
- Line 22: associated or free item `neg_impl`.
- Line 29: associated or free item `pos_impl`.
- Line 36: associated or free item `unknown_impl`.
- Line 41: associated or free item `main`.
- Feature gates under test: `negative_bounds`, `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 41, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 4 total.
- Diagnostic sample: `Line 11: the trait bound `T: !Copy` is not satisfied`.
- Diagnostic sample: `Line 16: the trait bound `T: !Copy` is not satisfied`.
- Diagnostic sample: `Line 31: the trait bound `Copyable: !Copy` is not satisfied`.
- Diagnostic sample: `Line 38: the trait bound `NotNecessarilyCopyable: !Copy` is not satisfied`.
