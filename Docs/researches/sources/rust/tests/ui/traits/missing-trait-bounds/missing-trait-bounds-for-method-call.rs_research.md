# Research: sources/rust/tests/ui/traits/missing-trait-bounds/missing-trait-bounds-for-method-call.rs
## Purpose
This Rust UI test exercises missing bound diagnostics in `sources/rust/tests/ui/traits/missing-trait-bounds/missing-trait-bounds-for-method-call.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 2: `struct Foo`.
- Line 6: `trait Bar`.
- Line 7: `fn foo`.
- Line 13: `fn bar`.
- Line 19: `struct Fin`.
- Line 26: `fn bar`.
- Line 31: `fn main`.
- Line 10: `impl <T: Default + Bar> Bar for Foo<T>`.
- Line 12: `impl <T> Foo<T>`.
- Line 23: `impl <T: Default + Bar> Bar for Fin<T>`.
- Line 25: `impl <T: Bar> Fin<T>`.
- Line 7: associated or free item `foo`.
- Line 13: associated or free item `bar`.
- Line 26: associated or free item `bar`.
- Line 31: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 31, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 15: the method`.
- Diagnostic sample: `Line 28: the method`.
