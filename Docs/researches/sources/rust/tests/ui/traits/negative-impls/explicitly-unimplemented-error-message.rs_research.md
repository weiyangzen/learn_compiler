# Research: sources/rust/tests/ui/traits/negative-impls/explicitly-unimplemented-error-message.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/explicitly-unimplemented-error-message.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: This tests issue #79683: note in the error message that the trait is

## Important APIs/Data Structures
- Line 1: `trait is`.
- Line 6: `struct Qux`.
- Line 12: `trait Bar`.
- Line 13: `fn bar`.
- Line 18: `trait Foo`.
- Line 19: `fn foo`.
- Line 23: `trait FooBar`.
- Line 24: `fn foo`.
- Line 33: `fn main`.
- Line 10: `impl !Clone for Qux`.
- Line 16: `impl !Bar for u32`.
- Line 27: `impl !Foo for Qux`.
- Line 29: `impl !FooBar for Qux`.
- Line 31: `impl !FooBar for u32`.
- Line 13: associated or free item `bar`.
- Line 19: associated or free item `foo`.
- Line 24: associated or free item `foo`.
- Line 33: associated or free item `main`.
- Feature gates under test: `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 33, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 15 total.
- Diagnostic sample: `Line 7: method `clone` not found for this`.
- Diagnostic sample: `Line 8: method `foo` not found for this`.
- Diagnostic sample: `Line 21: `Foo` defines an item `foo`, perhaps you need to implement it`.
- Diagnostic sample: `Line 35: no method named `clone` found for struct `Qux``.
- Diagnostic sample: `Line 36: method not found in `Qux``.
- Diagnostic sample: `Line 37: `Clone` defines an item `clone`, but is explicitly unimplemented`.
- Diagnostic sample: `Line 40: no method named `bar` found for type `u32``.
- Diagnostic sample: `Line 41: method not found in `u32``.
