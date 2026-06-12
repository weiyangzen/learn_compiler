# Research: sources/rust/tests/ui/derives/auxiliary/derive-no-std.rs

## Purpose
This auxiliary source supports derive tests for `derive-no-std`. It defines traits, macros, or no-std/proc-
macro-facing items that downstream listed tests import to exercise derive expansion across crate boundaries.
Source comments add this intent: Issue #16803

## Important APIs/Data Structures
- derive attributes: `Clone, Hash, PartialEq, Eq, PartialOrd, Ord,
         Debug, Default, Copy`, `Clone, Hash, PartialEq, Eq, PartialOrd, Ord,
         Debug, Copy`
- declared items: struct Foo (line 10), enum Bar (line 16), enum Void (line 23), struct Empty (line 26), struct AlsoEmpty (line 29)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `derive auxiliary` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Acts as an auxiliary crate for other listed tests rather than a standalone UI entry point.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ no-prefer-dynamic`
- harness expectation: `compile-fail`
- expected diagnostics: none inline in this source
- source size signal: 29 lines
