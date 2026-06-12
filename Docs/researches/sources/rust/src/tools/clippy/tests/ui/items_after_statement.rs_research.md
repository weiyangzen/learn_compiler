# Research: sources/rust/src/tools/clippy/tests/ui/items_after_statement.rs

## Purpose
This Clippy UI test fixture exercises item declarations placed after statements in blocks. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: do not lint this, because it needs to be after `a`.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::items_after_statements`, `clippy::uninlined_format_args`.
- Local data types include `S`.
- Implementation blocks cover `S`.
- Callable entry points and helpers include `ok`, `foo`, `last`, `main`, `mac`, `say_something`, `semicolon`, `new`, `item_from_macro`, `allow_attribute`.
- Notable macro calls include `println`, `macro_rules`, `b`, `static_assert_size`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (3 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 75 lines, 64 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::items_after_statements`, `clippy::uninlined_format_args`.
- Inline annotations provide 3 local diagnostic expectations for stderr comparison.
