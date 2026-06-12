# Research: sources/rust/tests/ui/traits/next-solver/assembly/assemble-normalizing-self-ty-impl-ambiguity.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/assembly/assemble-normalizing-self-ty-impl-ambiguity.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Checks that we do not get ambiguity by considering an impl

## Important APIs/Data Structures
- Line 7: `trait Trait`.
- Line 11: `fn impls_trait`.
- Line 13: `trait Id`.
- Line 14: `type Assoc`.
- Line 17: `type Assoc`.
- Line 20: `fn call`.
- Line 24: `fn main`.
- Line 9: `impl <'a, T: 'a> Trait<'a> for T`.
- Line 16: `impl <T> Id for T`.
- Line 11: associated or free item `impls_trait`.
- Line 14: associated or free item `Assoc`.
- Line 17: associated or free item `Assoc`.
- Line 20: associated or free item `call`.
- Line 24: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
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
