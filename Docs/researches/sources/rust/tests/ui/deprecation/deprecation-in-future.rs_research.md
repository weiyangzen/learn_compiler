# Research: sources/rust/tests/ui/deprecation/deprecation-in-future.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecation-in-future`. It exercises how `#[deprecated]` and
staged deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- feature gates: `staged_api`
- deprecated attributes: 1 occurrences
- declared items: fn deprecated_future (line 6), fn test (line 8), fn main (line 13)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `staged_api`
- crate lint/config attrs: `deny(deprecated_in_future)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 13 lines
