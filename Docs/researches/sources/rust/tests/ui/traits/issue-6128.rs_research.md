# Research: sources/rust/tests/ui/traits/issue-6128.rs
## Purpose
This Rust UI test exercises regression coverage in `sources/rust/tests/ui/traits/issue-6128.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 5: `trait Graph`.
- Line 6: `fn f`.
- Line 7: `fn g`.
- Line 11: `fn f`.
- Line 14: `fn g`.
- Line 19: `fn main`.
- Line 10: `impl <E> Graph<isize, E> for HashMap<isize, isize>`.
- Line 6: associated or free item `f`.
- Line 7: associated or free item `g`.
- Line 11: associated or free item `f`.
- Line 14: associated or free item `g`.

## Control Flow
- Execution or type checking enters `main` at line 19, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::collections::HashMap` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 6: methods `f` and `g` are never used`.
