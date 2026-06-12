# Research: sources/rust/tests/ui/traits/next-solver/coherence/ambiguity-causes-canonical-state-ice-2.rs
## Purpose
This Rust UI test exercises next trait solver, regression coverage in `sources/rust/tests/ui/traits/next-solver/coherence/ambiguity-causes-canonical-state-ice-2.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: A regression test for #124791. Computing ambiguity causes

## Important APIs/Data Structures
- Line 6: `trait ToOwned`.
- Line 7: `type Owned`.
- Line 10: `type Owned`.
- Line 13: `type Owned`.
- Line 16: `trait Overlap`.
- Line 9: `impl <T> ToOwned for T`.
- Line 12: `impl ToOwned for str`.
- Line 17: `impl <T: ToOwned<Owned = i8> + ?Sized> Overlap for T`.
- Line 18: `impl Overlap for str`.
- Line 7: associated or free item `Owned`.
- Line 10: associated or free item `Owned`.
- Line 13: associated or free item `Owned`.

## Control Flow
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
- Diagnostic sample: `Line 19: conflicting implementations of trait `Overlap``.
