# Research: sources/rust/src/tools/clippy/tests/ui/iter_without_into_iter.rs

## Purpose
This Clippy UI test fixture exercises types exposing iter methods without IntoIterator support. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: RPITIT is not stable, so we can't generally suggest it here yet; Incompatible signatures; ===========================.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::iter_without_into_iter`, `clippy::needless_lifetimes`.
- Imports/modules used by the fixture: `extern crate proc_macros;`.
- Local data types include `S1`, `S2`, `S3`, `S4`, `S5`, `S6`, `S7`, `S8`, `S9`, `S10`.
- Implementation blocks cover `S1`, `S2`, `Iterator<Item = &u8>`, `S3<'a>`, `S4`, `S5`, `S6`, `S7<T>`, `S8<T>`, `S9<T>`.
- Callable entry points and helpers include `iter`, `iter_mut`, `into_iter`, `main`.
- Notable macro calls include `todo`, `macro_rules`, `generate_impl`, `external`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `extern crate proc_macros`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (8 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 158 lines, 141 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::iter_without_into_iter`, `clippy::needless_lifetimes`.
- Inline annotations provide 8 local diagnostic expectations for stderr comparison.
