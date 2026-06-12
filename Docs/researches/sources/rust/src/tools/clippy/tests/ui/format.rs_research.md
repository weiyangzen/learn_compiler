# Research: sources/rust/src/tools/clippy/tests/ui/format.rs

## Purpose
This Clippy UI test fixture exercises formatting macro simplifications and suspicious format usage. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: We don't want to warn for non-string args; see issue #697.; We only want to warn about `format!` itself.; A `format!` inside a macro should not trigger a warning..

## Important APIs/Data Structures
- Clippy lint gates: `clippy::useless_format`, `clippy::print_literal`, `clippy::redundant_clone`, `clippy::to_string_in_format_args`, `clippy::needless_borrow`, `clippy::uninlined_format_args`, `clippy::needless_raw_string_hashes`, `clippy::useless_vec`, `clippy::literal_string_with_formatting_args`.
- Local data types include `Foo`.
- Callable entry points and helpers include `main`.
- Notable macro calls include `format`, `println`, `macro_rules`, `foo`, `vec`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (15 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 108 lines, 92 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::useless_format`, `clippy::print_literal`, `clippy::redundant_clone`, `clippy::to_string_in_format_args`, `clippy::needless_borrow`, `clippy::uninlined_format_args`, `clippy::needless_raw_string_hashes`, `clippy::useless_vec`, `clippy::literal_string_with_formatting_args`.
- Inline annotations provide 15 local diagnostic expectations for stderr comparison.
