# Research: sources/rust/tests/ui/traits/const-traits/rustc-impl-const-stability.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/rustc-impl-const-stability.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `staged_api`, `const_trait_impl`, `const_default`.

## Important APIs/Data Structures
- Line 8: `struct Data`.
- Line 14: `const Default`.
- Line 15: `fn default`.
- Line 14: `impl const Default for Data`.
- Line 15: associated or free item `default`.
- Feature gates under test: `staged_api`, `const_trait_impl`, `const_default`.

## Control Flow
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
