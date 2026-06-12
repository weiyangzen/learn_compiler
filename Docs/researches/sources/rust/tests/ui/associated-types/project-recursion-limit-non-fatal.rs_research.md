# Research: sources/rust/tests/ui/associated-types/project-recursion-limit-non-fatal.rs

## Purpose
This Rust UI test exercises associated type projection and normalization in `sources/rust/tests/ui/associated-types/project-recursion-limit-non-fatal.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `Query`, `AsQuery`, `Table`, `FilterDsl`, `HandleDelete`
- Structs: `AlternateTable`, `AlternateQuery`
- Functions: `main`
- Type aliases: `Query`, `PrimaryKey`, `Filter`, `Output`
- Associated types: `Query`, `PrimaryKey`, `Output`, `Filter`
- Impl blocks: `impl <T: Query> AsQuery for T`; `impl AsQuery for AlternateTable`; `impl Table for AlternateTable`; `impl <T, Predicate> FilterDsl<Predicate> for T where T: Table, T::Query: FilterDsl<Predicate>,`; `impl <Predicate> FilterDsl<Predicate> for AlternateQuery`; `impl <T> HandleDelete for T where T: Table, T::Query: FilterDsl<T::PrimaryKey>, Filter<T::Query, T::PrimaryKey>: ,`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for associated type projection and normalization.
- Harness directives shape compilation: `//@ check-pass`
- Relevant language/compiler subsystems: associated type bindings, generic associated types, impl Trait, borrow checker interactions, macros.

## Risks
- Trait solver or normalization changes can alter obligation ordering, overflow behavior, or the exact diagnostic site.
- Associated type projection tests are sensitive to false cycles, unconstrained parameters, and differences between definition-time and use-site obligations.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ check-pass`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 12: `type Query;`
- line 17: `impl AsQuery for AlternateTable {`
