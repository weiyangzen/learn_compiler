# Research: sources/rust/tests/ui/traits/impl-of-supertrait-has-wrong-lifetime-parameters.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl-of-supertrait-has-wrong-lifetime-parameters.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Check that when we test the supertrait we ensure consistent use of

## Important APIs/Data Structures
- Line 5: `trait T1`.
- Line 6: `fn x`.
- Line 9: `trait T2`.
- Line 10: `fn y`.
- Line 13: `struct S`.
- Line 19: `fn x`.
- Line 25: `fn y`.
- Line 30: `fn main`.
- Line 18: `impl <'a,'b> T1<'b> for S<'a, 'b>`.
- Line 24: `impl <'a,'b> T2<'a, 'b> for S<'a, 'b>`.
- Line 6: associated or free item `x`.
- Line 10: associated or free item `y`.
- Line 19: associated or free item `x`.
- Line 25: associated or free item `y`.

## Control Flow
- Execution or type checking enters `main` at line 30, where the fixture instantiates the relevant obligations.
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
- Diagnostic sample: `Line 24: cannot infer an appropriate lifetime`.
