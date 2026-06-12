# Research: sources/rust/tests/ui/self/arbitrary_self_types_not_allow_call_with_no_deref.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-not-allow-call-with-no-deref`. Source comments summarize the scenario as: this compiles fine, and desugars to `Foo::frobnicate_ref(&*foo_rc)`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- struct `CppRef`
- impl block
- fn `main`
- Attributes present: `#![feature(arbitrary_self_types)]`.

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
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![feature(arbitrary_self_types)]`.
- Source size: 38 line(s), 943 byte(s), from the listed file only.
