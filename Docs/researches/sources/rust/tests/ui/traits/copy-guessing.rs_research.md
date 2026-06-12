# Research: sources/rust/tests/ui/traits/copy-guessing.rs
## Purpose
This Rust UI test exercises Copy trait obligations in `sources/rust/tests/ui/traits/copy-guessing.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: "guessing" in trait selection can affect `copy_or_move`. Check that this

## Important APIs/Data Structures
- Line 4: `trait selection`.
- Line 10: `struct U`.
- Line 12: `struct S`.
- Line 13: `fn clone`.
- Line 17: `fn assert_impls_fn`.
- Line 19: `fn main`.
- Line 21: `type annotations`.
- Line 13: `impl <'a, T> Clone for S<'a, T>`.
- Line 15: `impl <'a> Copy for S<'a, Option<U>>`.
- Line 17: associated or free item `assert_impls_fn`.
- Line 19: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 19, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::mem` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 21: type annotations needed for `Option<_>``.
