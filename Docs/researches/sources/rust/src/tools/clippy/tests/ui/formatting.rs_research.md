# Research: sources/rust/src/tools/clippy/tests/ui/formatting.rs

## Purpose
This Clippy UI test fixture exercises source formatting edge cases that still need stable diagnostics. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: weird op_eq formatting:; those are ok:; possible missing comma in an array.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::if_same_then_else`, `clippy::deref_addrof`, `clippy::nonminimal_bool`.
- Callable entry points and helpers include `foo`, `main`.
- Notable macro calls include `vec`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (6 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 88 lines, 68 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::if_same_then_else`, `clippy::deref_addrof`, `clippy::nonminimal_bool`.
- Inline annotations provide 6 local diagnostic expectations for stderr comparison.
