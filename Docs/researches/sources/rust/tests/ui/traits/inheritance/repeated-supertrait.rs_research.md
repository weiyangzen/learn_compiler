# Research: sources/rust/tests/ui/traits/inheritance/repeated-supertrait.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/repeated-supertrait.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Test a case of a trait which extends the same supertrait twice, but

## Important APIs/Data Structures
- Line 2: `trait which`.
- Line 3: `type parameters`.
- Line 8: `trait CompareTo`.
- Line 9: `fn same_as`.
- Line 12: `trait CompareToInts`.
- Line 16: `fn same_as`.
- Line 20: `fn same_as`.
- Line 25: `fn with_obj`.
- Line 29: `fn with_trait`.
- Line 33: `fn with_ufcs1`.
- Line 37: `fn with_ufcs2`.
- Line 41: `fn main`.
- Line 15: `impl CompareTo<i64> for i64`.
- Line 19: `impl CompareTo<u64> for i64`.
- Line 23: `impl CompareToInts for i64`.
- Line 9: associated or free item `same_as`.
- Line 16: associated or free item `same_as`.
- Line 20: associated or free item `same_as`.
- Line 25: associated or free item `with_obj`.
- Line 29: associated or free item `with_trait`.
- Line 33: associated or free item `with_ufcs1`.
- Line 37: associated or free item `with_ufcs2`.
- Line 41: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 41, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
