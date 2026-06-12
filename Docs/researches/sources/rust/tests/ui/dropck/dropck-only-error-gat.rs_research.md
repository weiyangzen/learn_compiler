# Research: sources/rust/tests/ui/dropck/dropck-only-error-gat.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `dropck-only-error-gat.rs` (dropck only error gat). It carries expected diagnostics such as `ERROR the trait bound `<T1 as Trait1>::Associated: Clone` is not satisfied`.

## Important APIs/Data Structures
- Types/traits/unions: `Trait1`, `Trait2`, `GatTrait`, `GatStruct`, `OuterStruct`, `InnerStruct`, `Associated`, `Gat`.
- Functions/methods: `new`, `main`.
- Impl blocks of interest: `GatTrait for GatStruct`, `OuterStruct<T1, T2> where T1: Trait1, T2: Trait2<Associated = T1::Associated>,`.
- Expected diagnostics: `ERROR the trait bound `<T1 as Trait1>::Associated: Clone` is not satisfied`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 43 line(s), so review should focus on the local regression rather than broad project behavior.
