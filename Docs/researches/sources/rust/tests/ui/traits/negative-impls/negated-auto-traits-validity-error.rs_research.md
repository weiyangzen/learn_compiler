# Research: sources/rust/tests/ui/traits/negative-impls/negated-auto-traits-validity-error.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/negated-auto-traits-validity-error.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `auto_traits`, `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 3: `trait Foo`.
- Line 5: `struct AdditionalLt`.
- Line 7: `struct it`.
- Line 9: `struct AdditionalBound`.
- Line 10: `trait Bound`.
- Line 12: `struct it`.
- Line 14: `struct TwoParam`.
- Line 18: `struct ConcreteParam`.
- Line 22: `fn main`.
- Line 6: `impl <'a, T: 'a> !Foo for AdditionalLt<'a, T>`.
- Line 11: `impl <T: Bound> !Foo for AdditionalBound<T>`.
- Line 15: `impl <T> !Foo for TwoParam<T, T>`.
- Line 19: `impl !Foo for ConcreteParam<i32>`.
- Line 22: associated or free item `main`.
- Feature gates under test: `auto_traits`, `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 22, where the fixture instantiates the relevant obligations.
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
- Diagnostic sample: `Line 7: `!Foo` impl requires `T: 'a` but the struct it is implemented for does not`.
- Diagnostic sample: `Line 12: `!Foo` impl requires `T: Bound` but the struct it is implemented for does not`.
- Diagnostic sample: `Line 16: `!Foo` impls cannot be specialized`.
- Diagnostic sample: `Line 20: `!Foo` impls cannot be specialized`.
