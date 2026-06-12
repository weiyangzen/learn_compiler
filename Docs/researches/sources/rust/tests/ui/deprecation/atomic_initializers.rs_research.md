# Research: sources/rust/tests/ui/deprecation/atomic_initializers.rs

## Purpose
This UI test checks deprecation diagnostics for `atomic_initializers`. It exercises how `#[deprecated]` and
staged deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- declared items: static FOO (line 8), fn main (line 11)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- imports: `use std::sync::atomic::{AtomicIsize, ATOMIC_ISIZE_INIT}`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ run-rustfix`; `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: 0 error markers, 1 warning markers, 0 help markers, 0 note markers
- source size signal: 11 lines
