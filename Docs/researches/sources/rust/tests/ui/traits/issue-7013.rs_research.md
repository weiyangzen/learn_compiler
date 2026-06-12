# Research: sources/rust/tests/ui/traits/issue-7013.rs
## Purpose
This Rust UI test exercises regression coverage in `sources/rust/tests/ui/traits/issue-7013.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 4: `trait Foo`.
- Line 5: `fn set`.
- Line 8: `struct B`.
- Line 13: `fn set`.
- Line 19: `struct A`.
- Line 23: `fn main`.
- Line 12: `impl Foo for B`.
- Line 5: associated or free item `set`.
- Line 13: associated or free item `set`.
- Line 23: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 23, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::cell::RefCell` into the test namespace.
- Imports `std::rc::Rc` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 25: `Rc<RefCell<A>>` cannot be sent between threads safely`.
