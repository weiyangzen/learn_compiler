# Research: sources/rust/tests/ui/traits/next-solver/alias-relate/alias_eq_dont_use_normalizes_to_if_substs_eq.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/alias-relate/alias_eq_dont_use_normalizes_to_if_substs_eq.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: (should not pass, should be turned into a coherence-only test)

## Important APIs/Data Structures
- Line 10: `trait Foo`.
- Line 11: `type Assoc`.
- Line 18: `type Assoc`.
- Line 22: `type Assoc`.
- Line 26: `type Assoc`.
- Line 29: `fn output`.
- Line 36: `fn incomplete`.
- Line 47: `fn main`.
- Line 14: `impl <STOP> Foo<u8, STOP> for ()`.
- Line 21: `impl Foo<u16, i8> for ()`.
- Line 25: `impl Foo<u16, i16> for ()`.
- Line 11: associated or free item `Assoc`.
- Line 18: associated or free item `Assoc`.
- Line 22: associated or free item `Assoc`.
- Line 26: associated or free item `Assoc`.
- Line 29: associated or free item `output`.
- Line 36: associated or free item `incomplete`.
- Line 47: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 47, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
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
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
