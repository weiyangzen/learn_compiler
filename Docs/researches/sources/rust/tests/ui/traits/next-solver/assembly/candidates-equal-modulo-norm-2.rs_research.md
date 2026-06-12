# Research: sources/rust/tests/ui/traits/next-solver/assembly/candidates-equal-modulo-norm-2.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/assembly/candidates-equal-modulo-norm-2.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Regression test for trait-system-refactor-initiative#86. This previously

## Important APIs/Data Structures
- Line 8: `trait Bar`.
- Line 9: `type Item`.
- Line 10: `type Assoc`.
- Line 13: `struct Foo`.
- Line 21: `fn hello`.
- Line 26: `fn main`.
- Line 17: `impl <T: Bar<Item = u32>> Foo<T>`.
- Line 9: associated or free item `Item`.
- Line 10: associated or free item `Assoc`.
- Line 21: associated or free item `hello`.
- Line 26: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 26, where the fixture instantiates the relevant obligations.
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
