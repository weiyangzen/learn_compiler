# Research: sources/rust/tests/ui/traits/final/positions.rs
## Purpose
This Rust UI test exercises final trait item experiments in `sources/rust/tests/ui/traits/final/positions.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `final_associated_functions`, `associated_type_defaults`, `extern_types`, `inherent_associated_types`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Just for exercising the syntax positions

## Important APIs/Data Structures
- Line 7: `struct Foo`.
- Line 8: `struct cannot`.
- Line 10: `trait Trait`.
- Line 11: `trait cannot`.
- Line 13: `fn method`.
- Line 16: `type Foo`.
- Line 19: `const FOO`.
- Line 24: `fn method`.
- Line 27: `type Foo`.
- Line 30: `const FOO`.
- Line 35: `fn method`.
- Line 39: `type Foo`.
- Line 42: `const FOO`.
- Line 47: `fn foo`.
- Line 50: `type FooTy`.
- Line 53: `const FOO`.
- Line 59: `fn foo_extern`.
- Line 62: `type FooExtern`.
- 3 additional named declarations are present in the source.
- Line 70: associated or free item `main`.
- Feature gates under test: `final_associated_functions`, `associated_type_defaults`, `extern_types`, `inherent_associated_types`.

## Control Flow
- Execution or type checking enters `main` at line 70, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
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
- Expected diagnostic annotations: 19 total.
- Diagnostic sample: `Line 8: a struct cannot be `final``.
- Diagnostic sample: `Line 11: a trait cannot be `final``.
- Diagnostic sample: `Line 17: `final` is only allowed on associated functions in traits`.
- Diagnostic sample: `Line 20: `final` is only allowed on associated functions in traits`.
- Diagnostic sample: `Line 25: `final` is only allowed on associated functions in traits`.
- Diagnostic sample: `Line 28: `final` is only allowed on associated functions in traits`.
- Diagnostic sample: `Line 31: `final` is only allowed on associated functions in traits`.
- Diagnostic sample: `Line 36: `final` is only allowed on associated functions in traits`.
