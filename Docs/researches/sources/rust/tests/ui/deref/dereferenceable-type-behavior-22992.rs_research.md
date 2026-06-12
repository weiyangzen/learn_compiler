# Research: sources/rust/tests/ui/deref/dereferenceable-type-behavior-22992.rs

## Purpose
This UI test checks dereference, deref coercion, or `Deref`/`DerefMut` semantics for `dereferenceable-type-
behavior-22992`. It focuses on method lookup, loop desugaring, trait objects, pinning, callable dyn traits,
slices, fn type targets, or diagnostics for invalid dereferences. Source comments add this intent:
https://github.com/rust-lang/rust/issues/22992 I'll use @ to denote left side of the dot operator without the
Copy trait, (&A).m() would be a compilation error: cannot move out of borrowed content

## Important APIs/Data Structures
- declared items: struct X (line 4), impl std::ops::Deref for X (line 5), type Target (line 6), fn deref (line 7), trait M (line 10), impl M for i32 (line 11), impl M for X (line 12), impl M for &'a X (line 13), impl M for &'a &'b X (line 14), impl M for &'a &'b &'c X (line 15), trait RefM (line 17), impl RefM for i32 (line 18); 20 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `deref`,
`deref`, `deref`, `main`.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `deref` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to autoderef/autoref, method probe, coercion, trait object, and pin-related type checking paths.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 75 lines
