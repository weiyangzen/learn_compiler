# Research: sources/rust/tests/ui/traits/negative-impls/eager-mono.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/eager-mono.rs`. Its expected harness mode is build-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`.

## Important APIs/Data Structures
- Line 6: `trait Foo`.
- Line 7: `fn foo`.
- Line 12: `fn main`.
- Line 10: `impl !Foo for ()`.
- Line 7: associated or free item `foo`.
- Line 12: associated or free item `main`.
- Feature gates under test: `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 12, where the fixture instantiates the relevant obligations.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ build-pass`.
- Harness directive: `//@ compile-flags:-C link-dead-code=y`.
- Inferred test mode: `build-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
