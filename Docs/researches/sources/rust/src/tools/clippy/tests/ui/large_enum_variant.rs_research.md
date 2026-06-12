# Research: sources/rust/src/tools/clippy/tests/ui/large_enum_variant.rs

## Purpose
This Clippy UI test fixture exercises enum variants whose size imbalance may cause layout bloat. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: inlined "trait object"; fn(data, ptr, len); fn(data, ptr, len).

## Important APIs/Data Structures
- Clippy lint gates: `clippy::large_enum_variant`.
- Rust lint/feature attributes also shape compilation: `dead_code`, `unused_variables`.
- Imports/modules used by the fixture: `extern crate proc_macros;`, `use proc_macros::external;`, `mod issue11915 { use std::sync::atomic::AtomicPtr;`.
- Local data types include `Struct`, `Struct2`, `Foo`, `Bytes`, `Vtable`, `PublishWithBytes`, `PublishWithVec`, `LargeEnum`, `GenericEnumOk`, `GenericEnum2`.
- Implementation blocks cover `Clone for ManuallyCopyLargeEnum`, `Copy for ManuallyCopyLargeEnum`, `Clone for SomeGenericPossiblyCopyEnum<T>`, `Copy for SomeGenericPossiblyCopyEnum<T>`.
- Callable entry points and helpers include `clone`, `main`.
- Notable macro calls include `external`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `extern crate proc_macros`, `proc_macros::external`, `mod issue11915 { std::sync::atomic::AtomicPtr`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (20 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.

## Test/Build Signals
- Source size: 264 lines, 223 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::large_enum_variant`.
- Inline annotations provide 20 local diagnostic expectations for stderr comparison.
