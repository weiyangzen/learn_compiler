# Research: sources/rust/tests/ui/traits/next-solver/coercion/unfulfilled-unsize-coercion-recursion-limit.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/coercion/unfulfilled-unsize-coercion-recursion-limit.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: A regression test for https://github.com/rust-lang/trait-system-refactor-initiative/issues/266.

## Important APIs/Data Structures
- Line 8: `fn argument_coercion`.
- Line 10: `fn test`.
- Line 27: `struct Nested`.
- Line 30: `fn add`.
- Line 35: `fn main`.
- Line 29: `impl <T, R> Nested<T, R>`.
- Line 8: associated or free item `argument_coercion`.
- Line 30: associated or free item `add`.
- Line 35: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 35, where the fixture instantiates the relevant obligations.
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
