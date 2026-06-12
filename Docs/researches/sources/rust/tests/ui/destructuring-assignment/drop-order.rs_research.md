# Research: sources/rust/tests/ui/destructuring-assignment/drop-order.rs

## Purpose
This UI test covers destructuring assignment for `drop-order`. It checks accepted assignment patterns,
rejected left-hand sides, default binding mode restrictions, exhaustiveness, drop order, or diagnostics for
tuple, slice, struct, tuple-struct, and variant paths. Source comments add this intent: Test that let bindings
and destructuring assignments have consistent drop orders Check the drop order for let bindings: Check that
the drop order for destructuring assignment is the same:

## Important APIs/Data Structures
- declared items: static DROP_ORDER (line 10), struct DropRecorder (line 13), impl Drop for DropRecorder (line 14), fn drop (line 15), fn main (line 20)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `drop`, `main`.

## Dependencies
- imports: `use std::cell::RefCell`
- crate lint/config attrs: `allow(unused_variables, unused_assignments)`

## Integration Points
- Integrated as a rustc UI test in the `destructuring assignment` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to assignment lowering, pattern validation, place expression checking, exhaustiveness, and drop elaboration behavior.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Destructuring assignment tests are sensitive to pattern grammar, temporary lifetime/drop-order rules, and diagnostics distinguishing places from patterns.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 43 lines
