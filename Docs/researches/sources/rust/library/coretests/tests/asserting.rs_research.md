# Research: sources/rust/library/coretests/tests/asserting.rs

## Purpose

Tests internal assertion-capture traits used by assertion formatting.

## Important APIs and Data Structures

Important APIs are `core::asserting::{Capture, TryCaptureGeneric, TryCapturePrintable, Wrapper}` plus local test macro `test!` and marker structs `NoCopy`, `NoCopyNoDebug`, and `NoDebug`.

## Control Flow

The local macro generates tests that exercise capture behavior for values with and without `Copy` and `Debug`, ensuring printable and generic capture paths choose the expected wrapper forms.

## Dependencies

Depends on `core::asserting` internals and locally defined marker types.

## Integration Points

Part of coretests for assertion implementation details that support richer panic diagnostics.

## Risks

These are internal APIs, so changes to assertion capture design can require test updates. The test macro hides generated function names in macro expansion.

## Test and Build Signals

Test signal is successful macro expansion and passing capture behavior checks for copy/debug trait combinations.
