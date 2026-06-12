# Research: sources/rust/tests/ui/derives/deriving-hash.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-hash` in the `derive` area.
It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds, helper
attributes, or runtime correctness of derived methods. Source comments add this intent: test for hygiene name
collisions test #21714 issue #39137: single variant enum hash should not hash discriminant issue #39137

## Important APIs/Data Structures
- derive attributes: `Hash`
- declared items: struct Person (line 13), enum E (line 24), fn hash (line 26), struct FakeHasher (line 32), impl Hasher for FakeHasher<'a> (line 33), fn finish (line 34), fn write (line 38), fn fake_hash (line 43), struct OnlyOneByteHasher (line 47), impl Hasher for OnlyOneByteHasher (line 48), fn finish (line 49), fn write (line 53); 3 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `hash`, `finish`, `write`, `fake_hash`, `finish`, `write`,
`main`.

## Dependencies
- imports: `use std::hash::{Hash, SipHasher, Hasher}`; `use std::mem::size_of`
- crate lint/config attrs: `allow(dead_code)`, `allow(unused_imports)`, `allow(deprecated)`, `allow(non_camel_case_types)`, `allow(non_snake_case)`, `allow(overflowing_literals)`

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
- source size signal: 96 lines
