# Research: sources/rust/tests/ui/traits/negative-impls/negated-auto-traits-validity.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/negated-auto-traits-validity.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `auto_traits`, `negative_impls`. An in-file comment frames the scenario as: Leaving out the lifetime bound

## Important APIs/Data Structures
- Line 5: `trait Foo`.
- Line 6: `trait Bar`.
- Line 8: `struct NeedsOutlives`.
- Line 15: `struct NeedsSend`.
- Line 19: `trait bound`.
- Line 22: `fn main`.
- Line 10: `impl <'a, T: 'a> !Foo for NeedsOutlives<'a, T>`.
- Line 13: `impl <'a, T> !Bar for NeedsOutlives<'a, T>`.
- Line 17: `impl <T: Send> !Foo for NeedsSend<T>`.
- Line 20: `impl <T> !Bar for NeedsSend<T>`.
- Line 22: associated or free item `main`.
- Feature gates under test: `auto_traits`, `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 22, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
