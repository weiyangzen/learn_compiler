# Research: sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of.rs
## Purpose
This Rust UI test exercises default trait methods in `sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 4: `trait Equal`.
- Line 5: `fn eq`.
- Line 9: `fn neq`.
- Line 14: `struct T0`.
- Line 15: `struct T1`.
- Line 16: `struct T2`.
- Line 17: `struct T3`.
- Line 20: `fn eq`.
- Line 26: `fn neq`.
- Line 32: `fn eq`.
- Line 36: `fn neq`.
- Line 42: `trait items`.
- Line 44: `fn main`.
- Line 19: `impl Equal for T0`.
- Line 25: `impl Equal for T1`.
- Line 31: `impl Equal for T2`.
- Line 41: `impl Equal for T3`.
- Line 5: associated or free item `eq`.
- Line 9: associated or free item `neq`.
- Line 20: associated or free item `eq`.
- Line 26: associated or free item `neq`.
- Line 32: associated or free item `eq`.
- Line 36: associated or free item `neq`.
- Line 44: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 44, where the fixture instantiates the relevant obligations.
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
- Diagnostic sample: `Line 42: not all trait items implemented, missing one of: `eq`, `neq``.
