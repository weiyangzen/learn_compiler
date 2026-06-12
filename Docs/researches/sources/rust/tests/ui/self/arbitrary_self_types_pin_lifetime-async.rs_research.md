# Research: sources/rust/tests/ui/self/arbitrary_self_types_pin_lifetime-async.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-pin-lifetime-async`. Source comments summarize the scenario as: FIXME(Centril): extend with the rest of the non-`async fn` test when we allow `async fn`s inside traits and trait implementations.. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- impl block
- type `Alias`
- impl block
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Async syntax or future construction is present, so edition parsing and lowered async forms participate in the test.

## Dependencies
- Imports: `std::pin::Pin`, `std::task::{Context, Poll}`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `edition:2018`.
- Inline diagnostic expectation markers: 0.
- Source size: 35 line(s), 944 byte(s), from the listed file only.
