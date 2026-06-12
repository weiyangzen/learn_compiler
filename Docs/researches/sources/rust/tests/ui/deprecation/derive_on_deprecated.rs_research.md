# Research: sources/rust/tests/ui/deprecation/derive_on_deprecated.rs

## Purpose
This UI test checks deprecation diagnostics for `derive_on_deprecated`. It exercises how `#[deprecated]` and
staged deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- derive attributes: `Default`, `Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Default, Hash`
- deprecated attributes: 1 occurrences
- declared items: struct X (line 7), struct Step (line 11), fn main (line 15)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- crate lint/config attrs: `deny(deprecated)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 15 lines
