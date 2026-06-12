# Research: sources/rust/tests/ui/traits/inheritance/subst2.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/subst2.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 3: `trait Panda`.
- Line 4: `fn chomp`.
- Line 7: `trait Add`.
- Line 8: `fn add`.
- Line 11: `trait MyNum`.
- Line 13: `struct MyInt`.
- Line 16: `fn chomp`.
- Line 22: `fn add`.
- Line 27: `fn f`.
- Line 31: `fn mi`.
- Line 33: `fn main`.
- Line 15: `impl Panda<MyInt> for MyInt`.
- Line 21: `impl Add<MyInt, MyInt> for MyInt`.
- Line 25: `impl MyNum for MyInt`.
- Line 4: associated or free item `chomp`.
- Line 8: associated or free item `add`.
- Line 16: associated or free item `chomp`.
- Line 22: associated or free item `add`.
- Line 27: associated or free item `f`.
- Line 31: associated or free item `mi`.

## Control Flow
- Execution or type checking enters `main` at line 33, where the fixture instantiates the relevant obligations.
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
