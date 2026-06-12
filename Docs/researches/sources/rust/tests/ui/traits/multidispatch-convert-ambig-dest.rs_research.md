# Research: sources/rust/tests/ui/traits/multidispatch-convert-ambig-dest.rs
## Purpose
This Rust UI test exercises multi-dispatch inference in `sources/rust/tests/ui/traits/multidispatch-convert-ambig-dest.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Check that we get an error in a multidisptach scenario where the

## Important APIs/Data Structures
- Line 4: `trait Convert`.
- Line 5: `fn convert`.
- Line 9: `fn convert`.
- Line 15: `fn convert`.
- Line 20: `fn test`.
- Line 25: `fn a`.
- Line 27: `type annotations`.
- Line 30: `fn main`.
- Line 8: `impl Convert<i8> for i32`.
- Line 14: `impl Convert<i16> for i32`.
- Line 5: associated or free item `convert`.
- Line 9: associated or free item `convert`.
- Line 15: associated or free item `convert`.
- Line 20: associated or free item `test`.
- Line 25: associated or free item `a`.
- Line 30: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 30, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 27: type annotations needed`.
