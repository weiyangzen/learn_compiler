# Research: sources/rust/src/tools/clippy/tests/ui/functions.rs

## Purpose
This Clippy UI test fixture exercises function-level complexity and size lints. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: TOO_MANY_ARGUMENTS; don't lint extern fns; ok, we don't want to warn implementations.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::missing_safety_doc`, `clippy::uninlined_format_args`.
- Local data types include `Bar`, `Foo`.
- Implementation blocks cover `Bar`, `Foo for Bar`.
- Callable entry points and helpers include `good`, `bad`, `bad_multiline`, `extern_fn`, `ptr`, `good_method`, `bad_method`, `private`, `public`, `type_alias`.
- Notable macro calls include `println`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (16 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.

## Test/Build Signals
- Source size: 135 lines, 106 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::missing_safety_doc`, `clippy::uninlined_format_args`.
- Inline annotations provide 16 local diagnostic expectations for stderr comparison.
