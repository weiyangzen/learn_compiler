# Research: sources/rust/tests/ui/traits/negative-bounds/associated-constraints.rs
## Purpose
This Rust UI test exercises negative bound diagnostics in `sources/rust/tests/ui/traits/negative-bounds/associated-constraints.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_bounds`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 3: `trait Trait`.
- Line 4: `type Assoc`.
- Line 7: `fn test`.
- Line 8: `type constraints`.
- Line 10: `fn test2`.
- Line 11: `type constraints`.
- Line 13: `fn test3`.
- Line 14: `type constraints`.
- Line 16: `fn test4`.
- Line 17: `type constraints`.
- Line 19: `fn test5`.
- Line 22: `fn main`.
- Line 4: associated or free item `Assoc`.
- Line 7: associated or free item `test`.
- Line 10: associated or free item `test2`.
- Line 13: associated or free item `test3`.
- Line 16: associated or free item `test4`.
- Line 19: associated or free item `test5`.
- Line 22: associated or free item `main`.
- Feature gates under test: `negative_bounds`.

## Control Flow
- Execution or type checking enters `main` at line 22, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 8: associated type constraints not allowed on negative bounds`.
- Diagnostic sample: `Line 11: associated type constraints not allowed on negative bounds`.
- Diagnostic sample: `Line 14: associated type constraints not allowed on negative bounds`.
- Diagnostic sample: `Line 17: associated type constraints not allowed on negative bounds`.
- Diagnostic sample: `Line 20: parenthetical notation may not be used for negative bounds`.
