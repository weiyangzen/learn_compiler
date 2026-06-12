# Research: sources/rust/src/tools/clippy/tests/ui/functions_maxlines.rs

## Purpose
This Clippy UI test fixture exercises line-count limits for functions. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: println!("This is good.");.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::unused_unit`, `clippy::missing_safety_doc`, `clippy::too_many_lines`.
- Rust lint/feature attributes also shape compilation: `unused`.
- Local data types include `Foo`.
- Implementation blocks cover `Foo`.
- Callable entry points and helpers include `good_lines`, `bad_lines`, `main`.
- Notable macro calls include `println`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (2 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 278 lines, 272 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::unused_unit`, `clippy::missing_safety_doc`, `clippy::too_many_lines`.
- Inline annotations provide 2 local diagnostic expectations for stderr comparison.
