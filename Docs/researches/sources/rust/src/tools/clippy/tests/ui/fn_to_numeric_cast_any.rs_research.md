# Research: sources/rust/src/tools/clippy/tests/ui/fn_to_numeric_cast_any.rs

## Purpose
This Clippy UI test fixture exercises the broader function-to-number cast lint across integer widths. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Casting to the same function pointer type should be permitted.; Casting to a more concrete function pointer type should be permitted.; Casting a closure to a function pointer should be permitted..

## Important APIs/Data Structures
- Clippy lint gates: `clippy::fn_to_numeric_cast_any`, `clippy::fn_to_numeric_cast`, `clippy::fn_to_numeric_cast_with_truncation`.
- Rust lint/feature attributes also shape compilation: `function_casts_as_integer`.
- Local data types include `Struct`, `Trait`.
- Implementation blocks cover `Trait for Struct`.
- Callable entry points and helpers include `foo`, `generic_foo`, `static_method`, `fn_pointer_to_integer`, `static_method_to_integer`, `fn_with_fn_arg`, `fn_with_generic_static_trait_method`, `closure_to_fn_to_integer`, `fn_to_raw_ptr`, `cast_fn_to_self`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (16 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.

## Test/Build Signals
- Source size: 104 lines, 78 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::fn_to_numeric_cast_any`, `clippy::fn_to_numeric_cast`, `clippy::fn_to_numeric_cast_with_truncation`.
- Inline annotations provide 16 local diagnostic expectations for stderr comparison.
