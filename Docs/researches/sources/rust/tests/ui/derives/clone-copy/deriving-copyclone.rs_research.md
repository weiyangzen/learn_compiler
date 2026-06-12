# Research: sources/rust/tests/ui/derives/clone-copy/deriving-copyclone.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-copyclone` in the `clone-
copy` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent: this
will get a no-op Clone impl this will get a deep Clone impl A can be copied and cloned B<i32> can be copied
and cloned B<C> cannot be copied or cloned B<D> can be cloned but not copied

## Important APIs/Data Structures
- derive attributes: `Copy, Clone`, `Clone`
- declared items: struct A (line 3), struct B (line 10), struct C (line 15), fn is_copy (line 18), fn is_clone (line 19), fn main (line 21)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 3
diagnostic markers, with 3 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 3 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 37 lines
