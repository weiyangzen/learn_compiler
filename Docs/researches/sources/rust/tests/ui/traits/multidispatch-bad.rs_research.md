# Research: sources/rust/tests/ui/traits/multidispatch-bad.rs
## Purpose
This Rust UI test exercises multi-dispatch inference in `sources/rust/tests/ui/traits/multidispatch-bad.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Test that we detect an illegal combination of types.

## Important APIs/Data Structures
- Line 3: `trait Convert`.
- Line 4: `fn convert`.
- Line 8: `fn convert`.
- Line 13: `fn test`.
- Line 18: `fn a`.
- Line 22: `fn main`.
- Line 7: `impl Convert<u32> for i32`.
- Line 4: associated or free item `convert`.
- Line 8: associated or free item `convert`.
- Line 13: associated or free item `test`.
- Line 18: associated or free item `a`.
- Line 22: associated or free item `main`.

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
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 19: mismatched types`.
