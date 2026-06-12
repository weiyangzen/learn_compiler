# Research: sources/rust/tests/ui/self/arbitrary_self_types_pin_lifetime_mismatch-async.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-pin-lifetime-mismatch-async`. In compiletest terms, it anchors one or more compiler diagnostics.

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
- Imports: `std::pin::Pin`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 3.
- Source size: 21 line(s), 474 byte(s), from the listed file only.
