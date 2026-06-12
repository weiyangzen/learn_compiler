# Research: sources/rust-clippy/tests/ui/unused_peekable.rs

## Purpose

This UI test covers `clippy::unused_peekable` for iterators converted to `Peekable` without calling peek-specific methods, including locals, function returns, references, and consumed iterator methods.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_peekable`, `clippy::no_effect`, `clippy::unused_unit`. Functions: `main`, `invalid`, `returns_peekable`, `takes_ref`, `valid`, `takes_peekable`, `consume`, `consume_mut_ref`, and 5 more. Structs: `PeekableConsumer`, `PeekableWrapper`. Traits: `PeekTrait`. Macros: `make_me_a_peekable_please`, `peek_iter`. Imports and extern crates include `std::iter::{Empty, Peekable}`.

## Control Flow

`main` drives the primary positive and negative examples; macros `make_me_a_peekable_please`, `peek_iter` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 8 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::iter::{Empty, Peekable}`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_peekable.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 8 expected diagnostic annotations. Most common expected diagnostics: `unused_peekable` (8). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
