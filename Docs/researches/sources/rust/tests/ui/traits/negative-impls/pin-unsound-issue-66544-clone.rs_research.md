# Research: sources/rust/tests/ui/traits/negative-impls/pin-unsound-issue-66544-clone.rs
## Purpose
This Rust UI test exercises negative impl coherence, regression coverage in `sources/rust/tests/ui/traits/negative-impls/pin-unsound-issue-66544-clone.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: p_mut1 is okay: it does not point to the bad_addr

## Important APIs/Data Structures
- Line 5: `struct MyType`.
- Line 9: `fn clone`.
- Line 14: `fn main`.
- Line 16: `const MyType`.
- Line 21: `const _`.
- Line 25: `const _`.
- Line 7: `impl <'a> Clone for &'a mut MyType<'a>`.
- Line 9: associated or free item `clone`.
- Line 14: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 14, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::cell::Cell` into the test namespace.
- Imports `std::marker::PhantomPinned` into the test namespace.
- Imports `std::pin::Pin` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 8: E0751`.
