# Research: sources/rust/src/tools/clippy/tests/ui/inline_trait_bounds.rs

## Purpose
This Clippy UI test fixture exercises trait bound placement and inline bound style. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Free functions; Trait methods; Impl methods.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::inline_trait_bounds`, `clippy::multiple_bound_locations`.
- Rust lint/feature attributes also shape compilation: `invalid_type_param_default`.
- Local data types include `MyStruct`, `InlineStruct`, `InlineEnum`, `MyTrait`.
- Implementation blocks cover `MyStruct`, `MyTrait for MyStruct`.
- Callable entry points and helpers include `inline_simple`, `inline_multiple`, `inline_lifetime`, `inline_with_where`, `inline_with_const`, `inline_with_return`, `trait_method_inline`, `trait_method_default`, `trait_method_where`, `impl_method_inline`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- The fixture is organized around helper functions rather than runtime behavior; compiling the function bodies is enough to exercise the lint.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (13 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 94 lines, 69 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::inline_trait_bounds`, `clippy::multiple_bound_locations`.
- Inline annotations provide 13 local diagnostic expectations for stderr comparison.
