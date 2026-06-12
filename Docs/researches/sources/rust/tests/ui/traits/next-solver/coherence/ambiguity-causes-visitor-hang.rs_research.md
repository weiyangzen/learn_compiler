# Research: sources/rust/tests/ui/traits/next-solver/coherence/ambiguity-causes-visitor-hang.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/coherence/ambiguity-causes-visitor-hang.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Computing the ambiguity causes for the overlap ended up

## Important APIs/Data Structures
- Line 9: `trait RecursiveSuper`.
- Line 29: `type Assoc`.
- Line 32: `trait Super`.
- Line 33: `type A0`.
- Line 34: `type A1`.
- Line 35: `type A2`.
- Line 36: `type A3`.
- Line 37: `type A4`.
- Line 38: `type A5`.
- Line 39: `type A6`.
- Line 40: `type A7`.
- Line 41: `type A8`.
- Line 42: `type A9`.
- Line 43: `type A10`.
- Line 44: `type A11`.
- Line 45: `type A12`.
- Line 46: `type A13`.
- Line 47: `type A14`.
- 3 additional named declarations are present in the source.
- Line 52: `impl <T: RecursiveSuper> Overlap for T`.
- Line 53: `impl <T> Overlap for Box<T>`.
- Line 29: associated or free item `Assoc`.
- Line 33: associated or free item `A0`.
- Line 34: associated or free item `A1`.
- Line 35: associated or free item `A2`.
- Line 36: associated or free item `A3`.
- Line 37: associated or free item `A4`.
- Line 38: associated or free item `A5`.
- Line 39: associated or free item `A6`.
- Line 40: associated or free item `A7`.
- Line 41: associated or free item `A8`.

## Control Flow
- Execution or type checking enters `main` at line 56, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver=coherence`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 54: conflicting implementations of trait `Overlap` for type `Box<_>``.
