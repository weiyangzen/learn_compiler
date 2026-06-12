# Research: sources/rust/tests/ui/derives/clone-debug-dead-code.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `clone-debug-dead-code` in the
`derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent: Checks
that derived implementations of Clone and Debug do not contribute to dead code analysis (issue #84647). Custom
impl, still doesn't read f Custom impl that actually reads f

## Important APIs/Data Structures
- derive attributes: `Clone`, `Debug`, `Debug,Clone`
- declared items: struct A (line 6), struct B (line 10), struct C (line 14), struct D (line 18), struct E (line 21), impl Clone for E (line 24), fn clone (line 25), struct F (line 30), impl Clone for F (line 32), fn clone (line 33), fn main (line 38)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 5
diagnostic markers, with 5 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- crate lint/config attrs: `forbid(dead_code)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 5 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 45 lines
