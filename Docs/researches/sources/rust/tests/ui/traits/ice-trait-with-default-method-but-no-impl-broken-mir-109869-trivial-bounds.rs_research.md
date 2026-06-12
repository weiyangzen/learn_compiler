# Research: sources/rust/tests/ui/traits/ice-trait-with-default-method-but-no-impl-broken-mir-109869-trivial-bounds.rs
## Purpose
This Rust UI test exercises default trait methods, regression coverage in `sources/rust/tests/ui/traits/ice-trait-with-default-method-but-no-impl-broken-mir-109869-trivial-bounds.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `trivial_bounds`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: ICE 'broken MIR: bad assignment: NoSolution'

## Important APIs/Data Structures
- Line 2: `trait with`.
- Line 6: `trait Empty`.
- Line 12: `fn default`.
- Line 18: `fn main`.
- Line 8: `impl Default for dyn Empty`.
- Line 12: associated or free item `default`.
- Feature gates under test: `trivial_bounds`.

## Control Flow
- Execution or type checking enters `main` at line 18, where the fixture instantiates the relevant obligations.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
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
- Diagnostic sample: `Line 14: mismatched types`.
