# Research: sources/rust/src/tools/clippy/tests/ui/iter_next_loop.rs

## Purpose
This Clippy UI test fixture exercises manual next loops over iterators. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::iter_next_loop`.
- Rust lint/feature attributes also shape compilation: `dead_code`, `unused`, `for_loops_over_fallibles`.
- Local data types include `Unrelated`.
- Implementation blocks cover `Unrelated`.
- Callable entry points and helpers include `main`, `next`, `issue14630`.
- Notable macro calls include `macro_rules`, `dbg`, `mac`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (2 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 30 lines, 25 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::iter_next_loop`.
- Inline annotations provide 2 local diagnostic expectations for stderr comparison.
