# Research: sources/rust/tests/ui/derives/auxiliary/derive-marker-tricky.rs

## Purpose
This auxiliary source supports derive tests for `derive-marker-tricky`. It defines traits, macros, or no-
std/proc-macro-facing items that downstream listed tests import to exercise derive expansion across crate
boundaries.

## Important APIs/Data Structures
- internal rustc attrs: `rustc_copy_clone_marker`
- declared items: fn f (line 5)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- imports: `extern crate proc_macro`; `use proc_macro::*`

## Integration Points
- Integrated as a rustc UI test in the `derive auxiliary` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Acts as an auxiliary crate for other listed tests rather than a standalone UI entry point.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: none inline in this source
- source size signal: 10 lines
