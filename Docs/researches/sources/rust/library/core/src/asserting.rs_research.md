# Research: sources/rust/library/core/src/asserting.rs

## Purpose

`asserting.rs` contains hidden internal machinery for richer generic `assert!` diagnostics. It uses an autoref-specialization pattern to capture printable operands when they implement `Copy + Debug`, while still compiling for arbitrary operand types by reporting unavailable captures as `N/A`.

## Important APIs and Data Structures

- `TryCaptureWithoutDebug` and `TryCaptureWithDebug` are marker types selecting capture behavior.
- `TryCaptureGeneric<E, M>` is the fallback capture trait for arbitrary `E`.
- `TryCapturePrintable<E, M>` is the capture trait for printable values.
- `Capture<E, M>` stores `elem: Option<E>` plus a `PhantomData<M>` marker and has a `const fn new`.
- `Wrapper<T>` enables the autoref-specialization dispatch pattern.
- `Printable` is implemented for all `T: Copy + Debug`.
- `Debug for Capture<_, TryCaptureWithoutDebug>` prints `N/A`; `Debug for Capture<_, TryCaptureWithDebug>` prints the captured value or `N/A`.

## Control Flow

Generic assertion expansion can create a `Capture` initialized with `None`. For non-printable values, the generic `try_capture` impl for `&Wrapper<&E>` does nothing, leaving `None`. For printable values, the `TryCapturePrintable` impl for `Wrapper<&E>` stores a copied operand in `elem`. Later debug formatting either emits the captured value through `Debug` or `N/A`.

## Dependencies

The file depends only on `crate::fmt::{Debug, Formatter}` and `crate::marker::PhantomData`. It is intentionally hidden and unstable under `generic_assert_internals`, so it is coupled to compiler or macro expansion behavior rather than intended direct user APIs.

## Integration Points

This module supports generic assert diagnostics in `core`. It must align with assertion macro expansion that wraps operands in `Wrapper`, chooses marker types, and formats `Capture` values when an assertion fails. The `Printable` bound ensures captured values are cheap and safe to copy for diagnostics.

## Risks

The specialization pattern is subtle: changing receiver types such as `Wrapper<&E>` versus `&Wrapper<&E>` can alter which impl is selected. Capturing non-`Copy` values would risk moves or borrow/lifetime problems in assertions, so `Printable` must stay constrained. Because this is diagnostic infrastructure, regressions may appear as confusing or missing assertion messages rather than normal API failures.

## Test and Build Signals

Signals include compiler tests for generic assert output with printable and non-printable operands, short-circuiting assertions where some operands were not evaluated, and formatting of `Capture` as either operand debug output or `N/A`. Build coverage should include `no_std`/`core` contexts because this file uses only core formatting and marker primitives.
