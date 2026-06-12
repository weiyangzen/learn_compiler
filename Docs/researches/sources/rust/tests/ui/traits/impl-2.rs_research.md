# Research: sources/rust/tests/ui/traits/impl-2.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl-2.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 7: `trait Trait`.
- Line 8: `fn foo`.
- Line 14: `fn bar`.
- Line 18: `fn main`.
- Line 13: `impl <'a> dyn crate::Foo::Trait + 'a`.
- Line 8: associated or free item `foo`.
- Line 14: associated or free item `bar`.
- Line 18: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 18, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Declares module `Foo`, either inline or as a sibling fixture module.
- Declares module `Bar`, either inline or as a sibling fixture module.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
