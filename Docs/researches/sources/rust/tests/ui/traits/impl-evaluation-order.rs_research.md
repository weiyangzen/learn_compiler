# Research: sources/rust/tests/ui/traits/impl-evaluation-order.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl-evaluation-order.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Regression test for #79902

## Important APIs/Data Structures
- Line 3: `type in`.
- Line 11: `trait A`.
- Line 12: `type B`.
- Line 14: `trait M`.
- Line 16: `struct G`.
- Line 16: `const T`.
- Line 16: `const U`.
- Line 19: `fn clone`.
- Line 32: `type B`.
- Line 35: `fn is_m`.
- Line 37: `fn main`.
- Line 18: `impl <T, U> Clone for G<T, U>`.
- Line 24: `impl <T, U> Copy for G<T, U::B>`.
- Line 31: `impl A for ()`.
- Line 12: associated or free item `B`.
- Line 19: associated or free item `clone`.
- Line 32: associated or free item `B`.
- Line 35: associated or free item `is_m`.
- Line 37: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 37, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
