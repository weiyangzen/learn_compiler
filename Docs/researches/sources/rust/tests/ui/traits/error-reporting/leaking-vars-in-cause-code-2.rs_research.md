# Research: sources/rust/tests/ui/traits/error-reporting/leaking-vars-in-cause-code-2.rs
## Purpose
This Rust UI test exercises trait error reporting in `sources/rust/tests/ui/traits/error-reporting/leaking-vars-in-cause-code-2.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: The `cause` in `Obligation` is ignored by type folders. So infer vars in cause code is not

## Important APIs/Data Structures
- Line 3: `type folders`.
- Line 7: `trait Trait`.
- Line 8: `struct A`.
- Line 9: `struct B`.
- Line 11: `trait IncompleteGuidance`.
- Line 20: `type parameter`.
- Line 26: `fn impls_trait`.
- Line 28: `fn main`.
- Line 30: `trait bound`.
- Line 13: `impl <T> Trait<()> for A<T>`.
- Line 19: `impl <T, U> Trait<()> for B<T>`.
- Line 26: associated or free item `impls_trait`.
- Line 28: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 28, where the fixture instantiates the relevant obligations.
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
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 20: : the type parameter `U` is not constrained by the impl trait, self type, or predicates`.
- Diagnostic sample: `Line 30: : the trait bound `(): IncompleteGuidance` is not satisfied`.
