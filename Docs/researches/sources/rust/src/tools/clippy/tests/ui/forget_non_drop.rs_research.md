# Research: sources/rust/src/tools/clippy/tests/ui/forget_non_drop.rs

## Purpose
This Clippy UI test fixture exercises calls that forget values without meaningful Drop behavior. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Don't lint; Lint; Don't lint.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::forget_non_drop`.
- Imports/modules used by the fixture: `use core::mem::forget;`.
- Local data types include `Foo`, `Bar`, `Baz`.
- Implementation blocks cover `Drop for Bar`.
- Callable entry points and helpers include `forget_generic`, `main`, `drop`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `core::mem::forget`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (2 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 30 lines, 24 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::forget_non_drop`.
- Inline annotations provide 2 local diagnostic expectations for stderr comparison.
