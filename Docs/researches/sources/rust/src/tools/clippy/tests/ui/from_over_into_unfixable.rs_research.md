# Research: sources/rust/src/tools/clippy/tests/ui/from_over_into_unfixable.rs

## Purpose
This Clippy UI test fixture exercises manual Into implementations that should normally be From implementations. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The `unfixable` variant is especially about keeping suggestions conservative when spans, macro expansion, comments, or formatting make an automatic fix unsafe.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::from_over_into`.
- Local data types include `InMacro`, `WeirdUpperSelf`, `ContainsVal`, `Lval`, `Rval`.
- Implementation blocks cover `Into<InMacro> for String`, `Into<WeirdUpperSelf> for &'static [u8]`, `Into<u8> for ContainsVal`, `Into<Rval<Self>> for Lval<T>`.
- Callable entry points and helpers include `into`, `main`.
- Notable macro calls include `macro_rules`, `in_macro`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (4 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- A major risk is accidentally upgrading a suggestion to machine-applicable when the fixture is meant to prove it should remain unfixable.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 53 lines, 38 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::from_over_into`.
- Inline annotations provide 4 local diagnostic expectations for stderr comparison.
