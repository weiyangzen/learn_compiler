# Research: sources/rust/tests/ui/derives/coercepointee/auxiliary/another-proc-macro.rs

## Purpose
This auxiliary source supports derive tests for `another-proc-macro`. It defines traits, macros, or no-
std/proc-macro-facing items that downstream listed tests import to exercise derive expansion across crate
boundaries.

## Important APIs/Data Structures
- feature gates: `proc_macro_quote`
- declared items: fn derive (line 8), const _ (line 10), const ANOTHER_MACRO_DERIVED (line 11), fn pointee (line 18), const _ (line 23), const POINTEE_MACRO_ATTR_DERIVED (line 24), fn default (line 31), const _ (line 36), const DEFAULT_MACRO_ATTR_DERIVED (line 37)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `proc_macro_quote`
- imports: `extern crate proc_macro`; `use proc_macro::{TokenStream, quote}`

## Integration Points
- Integrated as a rustc UI test in the `derive auxiliary` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Acts as an auxiliary crate for other listed tests rather than a standalone UI entry point.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: none inline in this source
- source size signal: 41 lines
