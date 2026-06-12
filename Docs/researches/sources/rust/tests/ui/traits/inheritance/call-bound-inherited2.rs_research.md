# Research: sources/rust/tests/ui/traits/inheritance/call-bound-inherited2.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/call-bound-inherited2.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Call a function on Foo, given a T: Baz,

## Important APIs/Data Structures
- Line 4: `trait Foo`.
- Line 4: `fn f`.
- Line 5: `trait Bar`.
- Line 5: `fn g`.
- Line 6: `trait Baz`.
- Line 6: `fn h`.
- Line 8: `struct A`.
- Line 10: `fn f`.
- Line 11: `fn g`.
- Line 12: `fn h`.
- Line 16: `fn gg`.
- Line 20: `fn main`.
- Line 10: `impl Foo for A`.
- Line 11: `impl Bar for A`.
- Line 12: `impl Baz for A`.
- Line 16: associated or free item `gg`.

## Control Flow
- Execution or type checking enters `main` at line 20, where the fixture instantiates the relevant obligations.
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
