# Research: sources/rust/tests/ui/deprecation/deprecated-macro_escape-inner.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecated-macro_escape-inner`. It exercises how
`#[deprecated]` and staged deprecation metadata are reported across expressions, macros, derives, associated
items, fields, main functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- declared items: mod foo (line 3), fn main (line 7)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `main`.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: 0 error markers, 1 warning markers, 0 help markers, 0 note markers
- source size signal: 8 lines
