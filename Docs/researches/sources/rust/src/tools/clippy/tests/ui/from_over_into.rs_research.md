# Research: sources/rust/src/tools/clippy/tests/ui/from_over_into.rs

## Purpose
This Clippy UI test fixture exercises manual Into implementations that should normally be From implementations. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: this should throw an error; this is fine; non self/Self paths in expansions are fine.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::from_over_into`.
- Rust lint/feature attributes also shape compilation: `non_local_definitions`, `unused`.
- Local data types include `StringWrapper`, `SelfType`, `X`, `SelfKeywords`, `ExplicitPaths`, `A`, `PathInExpansion`, `FromOverInto`, `Hello`, `MyInt`.
- Implementation blocks cover `Into<StringWrapper> for String`, `Into<SelfType> for String`, `X`, `Into<SelfKeywords> for X`, `core::convert::Into<bool> for crate::ExplicitPaths`, `From<String> for A`, `Into<String> for PathInExpansion`, `Into<FromOverInto<T>> for Vec<T>`, `Into<()> for Hello`, `Into<i64> for MyInt`.
- Callable entry points and helpers include `into`, `from`, `msrv_1_40`, `msrv_1_41`, `issue_12138`, `issue_112502`, `issue_16823`, `main`.
- Notable macro calls include `panic`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (8 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 139 lines, 111 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::from_over_into`.
- Inline annotations provide 8 local diagnostic expectations for stderr comparison.
