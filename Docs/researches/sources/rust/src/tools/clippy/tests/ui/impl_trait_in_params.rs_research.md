# Research: sources/rust/src/tools/clippy/tests/ui/impl_trait_in_params.rs

## Purpose
This Clippy UI test fixture exercises impl Trait in argument position where generic parameters may be clearer. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Should warn; Shouldn't warn; ------ IMPLS.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::impl_trait_in_params`.
- Rust lint/feature attributes also shape compilation: `unused`.
- Local data types include `S`, `Trait`, `AnotherTrait`, `Public`, `Private`.
- Implementation blocks cover `Trait)`, `AnotherTrait<u32>)`, `S`, `Public for S`.
- Callable entry points and helpers include `a`, `c`, `b`, `e`, `d`, `t`, `tt`, `h`, `i`, `j`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (4 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 50 lines, 39 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::impl_trait_in_params`.
- Inline annotations provide 4 local diagnostic expectations for stderr comparison.
