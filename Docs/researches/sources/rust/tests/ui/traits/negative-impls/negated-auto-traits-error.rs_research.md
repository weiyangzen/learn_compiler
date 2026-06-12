# Research: sources/rust/tests/ui/traits/negative-impls/negated-auto-traits-error.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/negated-auto-traits-error.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: The dummy functions are used to avoid adding new cfail files.

## Important APIs/Data Structures
- Line 10: `struct Outer`.
- Line 12: `struct Outer2`.
- Line 16: `fn is_send`.
- Line 17: `fn is_sync`.
- Line 19: `fn dummy`.
- Line 20: `struct TestType`.
- Line 28: `fn dummy1b`.
- Line 29: `struct TestType`.
- Line 36: `fn dummy1c`.
- Line 37: `struct TestType`.
- Line 44: `fn dummy2`.
- Line 45: `struct TestType`.
- Line 52: `fn dummy3`.
- Line 53: `struct TestType`.
- Line 60: `fn main`.
- Line 61: `struct TestType`.
- Line 14: `impl <T: Send> Sync for Outer2<T>`.
- Line 21: `impl !Send for TestType`.
- Line 30: `impl !Send for TestType`.
- Line 38: `impl !Send for TestType`.
- Line 46: `impl !Send for TestType`.
- Line 54: `impl !Send for TestType`.
- Line 62: `impl !Send for TestType`.
- Line 16: associated or free item `is_send`.
- Line 17: associated or free item `is_sync`.
- Line 19: associated or free item `dummy`.
- Line 28: associated or free item `dummy1b`.
- Line 36: associated or free item `dummy1c`.
- Line 44: associated or free item `dummy2`.
- Line 52: associated or free item `dummy3`.
- Line 60: associated or free item `main`.
- Feature gates under test: `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 60, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::marker::Send` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 7 total.
- Diagnostic sample: `Line 24: `dummy::TestType` cannot be sent between threads safely`.
- Diagnostic sample: `Line 25: `dummy::TestType` cannot be sent between threads safely`.
- Diagnostic sample: `Line 33: `dummy1b::TestType` cannot be sent between threads safely`.
- Diagnostic sample: `Line 41: `dummy1c::TestType` cannot be sent between threads safely`.
- Diagnostic sample: `Line 49: `dummy2::TestType` cannot be sent between threads safely`.
- Diagnostic sample: `Line 57: `dummy3::TestType` cannot be sent between threads safely`.
- Diagnostic sample: `Line 67: `main::TestType` cannot be sent between threads safely`.
