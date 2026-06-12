# Research: sources/rust/tests/ui/derives/clone-copy/clone-vector-element-size.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `clone-vector-element-size` in the
`clone-copy` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated
types, bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent:
Regression test for https://github.com/rust-lang/rust/issues/104037. LLVM used to hit an assertion "Vector
elements must have same size" when compiling derived Clone with MIR optimisation level of 3.

## Important APIs/Data Structures
- derive attributes: `Clone`, `Clone, Copy`
- declared items: struct Foo (line 9), struct Bar (line 12), fn main (line 14)

## Control Flow
The UI harness expects this source to build pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- compile flags: `//@ compile-flags: -Zmir-opt-level=3 -Copt-level=3`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ build-pass`; `//@ compile-flags: -Zmir-opt-level=3 -Copt-level=3`
- harness expectation: `build-pass`
- expected diagnostics: none inline in this source
- source size signal: 17 lines
