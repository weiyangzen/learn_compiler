# Research: sources/rust/src/tools/clippy/tests/ui/infallible_destructuring_match.rs

## Purpose
This Clippy UI test fixture exercises matches used for infallible destructuring. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: This should lint!; This shouldn't (inside macro); This shouldn't!.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::let_and_return`, `clippy::uninhabited_references`.
- Rust lint/feature attributes also shape compilation: `dead_code`, `unreachable_code`, `unused_variables`.
- Local data types include `TupleStruct`, `NonCopy`, `TupleStructWithNonCopy`, `SingleVariantEnum`, `EmptyEnum`.
- Implementation blocks cover `EmptyEnum`.
- Callable entry points and helpers include `infallible_destructuring_match_enum`, `infallible_destructuring_match_struct`, `infallible_destructuring_match_struct_with_noncopy`, `never_enum`, `match_on`, `main`.
- Notable macro calls include `lint`, `macro_rules`, `t`, `this`, `match_enum`, `match_struct`, `match_never_enum`, `here`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (4 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 135 lines, 105 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::let_and_return`, `clippy::uninhabited_references`.
- Inline annotations provide 4 local diagnostic expectations for stderr comparison.
