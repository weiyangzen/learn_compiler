# Research: sources/rust/tests/ui/traits/inheritance/auxiliary/auto_xc_2.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/auxiliary/auto_xc_2.rs`. Its expected harness mode is auxiliary crate, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 1: `trait Foo`.
- Line 1: `fn f`.
- Line 2: `trait Bar`.
- Line 2: `fn g`.
- Line 3: `trait Baz`.
- Line 3: `fn h`.
- Line 5: `struct A`.
- Line 7: `fn f`.
- Line 8: `fn g`.
- Line 9: `fn h`.
- Line 7: `impl Foo for A`.
- Line 8: `impl Bar for A`.
- Line 9: `impl Baz for A`.

## Control Flow
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- This is an auxiliary crate intended to be built by another UI test via `aux-build`, so its public items are integration surface for companion fixtures.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Downstream fixtures may rely on these public definitions, so changing names or signatures can break tests outside this single file.

## Test/Build Signals
- Inferred test mode: `auxiliary crate`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
