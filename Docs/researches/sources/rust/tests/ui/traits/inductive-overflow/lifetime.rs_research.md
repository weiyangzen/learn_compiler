# Research: sources/rust/tests/ui/traits/inductive-overflow/lifetime.rs
## Purpose
This Rust UI test exercises overflow handling in `sources/rust/tests/ui/traits/inductive-overflow/lifetime.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Test that we don't hit the recursion limit for short cycles involving lifetimes.

## Important APIs/Data Structures
- Line 6: `trait NotAuto`.
- Line 7: `trait Y`.
- Line 8: `type P`.
- Line 12: `type P`.
- Line 15: `struct C`.
- Line 16: `struct X`.
- Line 20: `trait bound`.
- Line 23: `fn is_send`.
- Line 27: `fn main`.
- Line 11: `impl <'a> Y for C<'a>`.
- Line 18: `impl <T: NotAuto> NotAuto for Box<T>`.
- Line 19: `impl <T: Y> NotAuto for X<T> where T::P: NotAuto`.
- Line 21: `impl <'a> NotAuto for C<'a>`.
- Line 8: associated or free item `P`.
- Line 12: associated or free item `P`.
- Line 23: associated or free item `is_send`.
- Line 27: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 27, where the fixture instantiates the relevant obligations.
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
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 19: : required`.
- Diagnostic sample: `Line 20: unsatisfied trait bound introduced here`.
- Diagnostic sample: `Line 24: : required`.
- Diagnostic sample: `Line 25: : required`.
- Diagnostic sample: `Line 30: overflow evaluating`.
