# Research: sources/rust/tests/ui/self/arbitrary-self-types-dyn-incompatible.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-dyn-incompatible`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- trait `Foo`
- trait `Bar`
- impl block
- impl block
- fn `make_foo`
- fn `make_bar`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::rc::Rc`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 1.
- Source size: 38 line(s), 579 byte(s), from the listed file only.
