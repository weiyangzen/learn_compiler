# Research: sources/rust/tests/ui/traits/generic_param_mismatch_in_unsatisfied_projection.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/generic_param_mismatch_in_unsatisfied_projection.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `unboxed_closures`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: ! This test used to ICE: #121134

## Important APIs/Data Structures
- Line 9: `trait Output`.
- Line 10: `type Type`.
- Line 13: `struct Wrapper`.
- Line 16: `fn do_something_wrapper`.
- Line 19: `trait takes`.
- Line 24: `fn main`.
- Line 15: `impl Wrapper`.
- Line 10: associated or free item `Type`.
- Line 16: associated or free item `do_something_wrapper`.
- Line 24: associated or free item `main`.
- Feature gates under test: `unboxed_closures`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 19: : trait takes 0 generic arguments but 1 generic argument was supplied`.
