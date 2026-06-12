# Research: sources/rust/tests/ui/destructuring-assignment/struct-or-enum-variant-path.rs

## Purpose
This UI test covers destructuring assignment for `struct-or-enum-variant-path`. It checks accepted assignment
patterns, rejected left-hand sides, default binding mode restrictions, exhaustiveness, drop order, or
diagnostics for tuple, slice, struct, tuple-struct, and variant paths.

## Important APIs/Data Structures
- declared items: struct S (line 3), enum E (line 5), type A (line 9), fn main (line 11), impl S (line 26), fn check (line 27), impl E (line 34), fn check (line 35)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `destructuring assignment` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to assignment lowering, pattern validation, place expression checking, exhaustiveness, and drop elaboration behavior.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Destructuring assignment tests are sensitive to pattern grammar, temporary lifetime/drop-order rules, and diagnostics distinguishing places from patterns.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 40 lines
