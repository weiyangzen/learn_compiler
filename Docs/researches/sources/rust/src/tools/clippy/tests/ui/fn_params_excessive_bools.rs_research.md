# Research: sources/rust/src/tools/clippy/tests/ui/fn_params_excessive_bools.rs

## Purpose
This Clippy UI test fixture exercises function signatures with many boolean parameters and the readability warning around them. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Should not lint, most of the time users have no control over extern function signatures; should warn for trait functions with and without body; Should not lint because the trait might not be changeable by the user.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::fn_params_excessive_bools`, `clippy::too_many_arguments`.
- Local data types include `S`, `Trait`, `functions`, `might`, `definition`.
- Implementation blocks cover `S`, `Trait for S`.
- Callable entry points and helpers include `f`, `fff`, `k`, `g`, `h`, `e`, `t`, `i`, `main`, `n`.
- Notable macro calls include `macro_rules`, `foo`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (7 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.

## Test/Build Signals
- Source size: 60 lines, 52 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::fn_params_excessive_bools`, `clippy::too_many_arguments`.
- Inline annotations provide 7 local diagnostic expectations for stderr comparison.
