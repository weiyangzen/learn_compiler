# Research: sources/rust/src/tools/clippy/tests/ui/future_not_send.rs

## Purpose
This Clippy UI test fixture exercises async futures whose captured state prevents Send. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::future_not_send`, `clippy::manual_async_fn`.
- Imports/modules used by the fixture: `use std::cell::Cell;`, `use std::future::Future;`, `use std::rc::Rc;`, `use std::sync::Arc;`.
- Local data types include `Dummy`.
- Implementation blocks cover `Dummy`, `std::future::Future<Output = bool>`.
- Callable entry points and helpers include `private_future`, `public_future`, `public_send`, `private_future2`, `public_future2`, `public_send2`, `generic_future`, `maybe_send_generic_future`, `maybe_send_generic_future2`, `generic_future_always_unsend`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::cell::Cell`, `std::future::Future`, `std::rc::Rc`, `std::sync::Arc`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (8 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 110 lines, 85 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::future_not_send`, `clippy::manual_async_fn`.
- Inline annotations provide 8 local diagnostic expectations for stderr comparison.
