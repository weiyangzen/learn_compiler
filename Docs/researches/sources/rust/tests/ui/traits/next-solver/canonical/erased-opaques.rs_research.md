# Research: sources/rust/tests/ui/traits/next-solver/canonical/erased-opaques.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/canonical/erased-opaques.rs`. Its expected harness mode is build-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: This test explores a funny case when handling opaque types:

## Important APIs/Data Structures
- Line 22: `type accesses`.
- Line 24: `struct Foo`.
- Line 27: `fn from`.
- Line 26: `impl From<()> for Foo`.
- Line 27: associated or free item `from`.

## Control Flow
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
- Harness directive: `//@ build-pass`.
- Harness directive: `//@ edition: 2021`.
- Harness directive: `//@ compile-flags: -C debuginfo=1 --crate-type=lib`.
- Inferred test mode: `build-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
