# Research: sources/rust/tests/ui/deprecation/deprecated_main_function.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecated_main_function`. It exercises how `#[deprecated]`
and staged deprecation metadata are reported across expressions, macros, derives, associated items, fields,
main functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- deprecated attributes: 1 occurrences
- declared items: fn main (line 5)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `main`.

## Dependencies
- compile flags: `//@ compile-flags:-Zforce-unstable-if-unmarked`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ run-pass`; `//@ compile-flags:-Zforce-unstable-if-unmarked`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 5 lines
