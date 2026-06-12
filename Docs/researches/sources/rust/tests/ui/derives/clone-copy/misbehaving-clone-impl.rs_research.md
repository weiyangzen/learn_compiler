# Research: sources/rust/tests/ui/derives/clone-copy/misbehaving-clone-impl.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `misbehaving-clone-impl` in the
`clone-copy` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated
types, bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent:
Test that #[derive(Copy, Clone)] produces a shallow copy even when a member violates RFC 1521 A struct that
pretends to be Copy, but actually does something in its Clone impl Static cooperating with the rogue Clone
impl this makes Clone vs Copy observable This struct is actually Copy... at least, it thinks it is!

## Important APIs/Data Structures
- derive attributes: `Copy, Clone`, `Copy`
- declared items: struct Liar (line 10), static CLONED (line 13), impl Clone for Liar (line 15), fn clone (line 16), struct Innocent (line 26), impl Innocent (line 28), fn new (line 29), fn main (line 34)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `clone`, `new`, `main`.

## Dependencies
- imports: `use std::sync::atomic::{AtomicBool, Ordering}`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 38 lines
