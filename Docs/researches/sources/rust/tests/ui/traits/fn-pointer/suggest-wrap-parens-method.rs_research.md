# Research: sources/rust/tests/ui/traits/fn-pointer/suggest-wrap-parens-method.rs
## Purpose
This Rust UI test exercises function pointer trait behavior in `sources/rust/tests/ui/traits/fn-pointer/suggest-wrap-parens-method.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 3: `trait Foo`.
- Line 7: `trait Bar`.
- Line 8: `fn do_stuff`.
- Line 12: `fn main`.
- Line 14: `trait bound`.
- Line 5: `impl Foo for fn()`.
- Line 10: `impl <T> Bar for T`.
- Line 8: associated or free item `do_stuff`.
- Line 12: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 12, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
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
- Harness directive: `//@ run-rustfix`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 14: the trait bound`.
