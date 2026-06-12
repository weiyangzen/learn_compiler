# Research: sources/rust/tests/ui/destructuring-assignment/struct_destructure_fail.rs

## Purpose
This UI test covers destructuring assignment for `struct_destructure_fail`. It checks accepted assignment
patterns, rejected left-hand sides, default binding mode restrictions, exhaustiveness, drop order, or
diagnostics for tuple, slice, struct, tuple-struct, and variant paths.

## Important APIs/Data Structures
- declared items: struct Struct (line 1), fn main (line 6)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 5
diagnostic markers, with 5 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `destructuring assignment` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to assignment lowering, pattern validation, place expression checking, exhaustiveness, and drop elaboration behavior.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Destructuring assignment tests are sensitive to pattern grammar, temporary lifetime/drop-order rules, and diagnostics distinguishing places from patterns.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 5 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 16 lines
