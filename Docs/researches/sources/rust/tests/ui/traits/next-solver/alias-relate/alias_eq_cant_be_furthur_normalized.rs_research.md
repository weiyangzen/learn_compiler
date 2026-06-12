# Research: sources/rust/tests/ui/traits/next-solver/alias-relate/alias_eq_cant_be_furthur_normalized.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/alias-relate/alias_eq_cant_be_furthur_normalized.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: check that a goal such as `alias-eq(<T as TraitB>::Assoc<bool>, <T as TraitB>::Assoc<?0>)`

## Important APIs/Data Structures
- Line 9: `trait TraitA`.
- Line 11: `trait TraitB`.
- Line 12: `type Assoc`.
- Line 18: `type Assoc`.
- Line 21: `fn needs_a`.
- Line 23: `fn bar`.
- Line 27: `fn main`.
- Line 15: `impl <T: TraitB> TraitA for (T, T::Assoc<bool>)`.
- Line 17: `impl TraitB for i32`.
- Line 12: associated or free item `Assoc`.
- Line 18: associated or free item `Assoc`.
- Line 21: associated or free item `needs_a`.
- Line 23: associated or free item `bar`.
- Line 27: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 27, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
