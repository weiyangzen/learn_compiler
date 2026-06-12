# Research: sources/rust/src/tools/clippy/tests/ui/from_raw_with_void_ptr.rs

## Purpose
This Clippy UI test fixture exercises raw pointer conversion from void pointers into owning pointer APIs. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: must lint; shouldn't be linted; shouldn't be linted.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::from_raw_with_void_ptr`, `clippy::unnecessary_cast`.
- Imports/modules used by the fixture: `use std::ffi::c_void;`, `use std::rc::Rc;`, `use std::sync::Arc;`.
- Callable entry points and helpers include `main`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::ffi::c_void`, `std::rc::Rc`, `std::sync::Arc`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (5 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.

## Test/Build Signals
- Source size: 40 lines, 32 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::from_raw_with_void_ptr`, `clippy::unnecessary_cast`.
- Inline annotations provide 5 local diagnostic expectations for stderr comparison.
