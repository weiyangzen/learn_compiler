# Research: sources/rust/tests/ui/traits/next-solver/coercion/unsize-coercion-recursion-limit.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/coercion/unsize-coercion-recursion-limit.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: A test to ensure that unsized coercion is not aborted when visiting a nested goal that

## Important APIs/Data Structures
- Line 10: `struct W`.
- Line 11: `type Four`.
- Line 12: `type Sixteen`.
- Line 14: `fn ret`.
- Line 18: `fn please_coerce`.
- Line 25: `fn main`.
- Line 11: associated or free item `Four`.
- Line 12: associated or free item `Sixteen`.
- Line 14: associated or free item `ret`.
- Line 18: associated or free item `please_coerce`.
- Line 25: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 25, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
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
