# Research: sources/rust/library/core/src/panic/unwind_safe.rs

## Purpose

This file defines Rust's core unwind-safety marker traits and the `AssertUnwindSafe<T>` wrapper. These APIs model whether values can safely cross a `catch_unwind` boundary without making it easy to observe broken logical invariants after a panic.

The traits are advisory rather than unsafe contracts, but they are important bounds for panic-catching APIs in `std`.

## Important APIs/Data Structures

- `pub auto trait UnwindSafe {}` marks types safe to transfer across an unwind boundary.
- `pub auto trait RefUnwindSafe {}` marks types whose shared references are unwind safe; `UnsafeCell` opts out.
- `pub struct AssertUnwindSafe<T>(pub T)` is a wrapper that asserts unwind safety for a value.
- Negative and positive impls define the key model: `&mut T` is not `UnwindSafe`, `&T` is `UnwindSafe` when `T: RefUnwindSafe`, raw pointers are unwind safe under `RefUnwindSafe`, `UnsafeCell<T>` is not `RefUnwindSafe`, and atomics are `RefUnwindSafe` when the target supports their load/store width.
- `AssertUnwindSafe<T>` implements `UnwindSafe`, `RefUnwindSafe`, `Deref`, `DerefMut`, `FnOnce`, `Debug`, `Default`, `Future`, unstable `AsyncIterator`, and `From<T>` when `T: UnwindSafe`.

## Control Flow

The marker traits themselves have no runtime control flow. Their behavior is trait-system inference through auto traits, negative impls, and structural composition.

`AssertUnwindSafe` runtime forwarding is straightforward: `Deref`/`DerefMut` return `&self.0` or `&mut self.0`; `FnOnce` calls the wrapped closure; `Debug` formats a tuple; `Default` delegates to `T::default`; `From<T>` wraps the value.

The `Future` and `AsyncIterator` impls project `Pin<&mut AssertUnwindSafe<_>>` to the inner pinned field using unchecked pin projection, then delegate `poll` or `poll_next`. `AsyncIterator::size_hint` delegates directly to the inner iterator.

## Dependencies

The file depends on `crate::cell::UnsafeCell`, `crate::fmt`, `crate::future::Future`, `crate::async_iter::AsyncIterator`, `crate::marker::PointeeSized`, `crate::ops::{Deref, DerefMut}`, `crate::pin::Pin`, `crate::ptr::{NonNull, Unique}`, and `crate::task::{Context, Poll}`.

It conditionally depends on atomic types under `crate::sync::atomic` through target cfgs such as `target_has_atomic_load_store = "ptr"`, `"8"`, `"16"`, `"32"`, `"64"`, and `"128"`.

## Integration Points

`UnwindSafe` and `RefUnwindSafe` are reexported from `core::panic` and used by `std::panic::catch_unwind`. Diagnostics use `#[rustc_diagnostic_item]` and `diagnostic::on_unimplemented` messages to explain why a captured value may not cross an unwind boundary.

`AssertUnwindSafe` integrates with closures, futures, and async iterators so users can wrap either an entire callable/asynchronous computation or selected captured values. Atomic impls integrate the marker model with synchronization primitives that do not expose broken invariants through shared references in the same way as `UnsafeCell`.

## Risks

Because these are marker traits, incorrect impls can weaken important diagnostics and allow users to ignore real logical invariant risks. Conversely, overly strict negative impls can make `catch_unwind` ergonomics worse.

The pin projection in `Future` and `AsyncIterator` impls is unsafe and assumes `AssertUnwindSafe` is a transparent wrapper with structural pinning over its field. Adding fields or changing wrapper semantics would require revisiting that safety argument.

The `From<T> for AssertUnwindSafe<T>` impl is only for `T: UnwindSafe`, because wrapping already-safe values is always correct. Broader conversion could hide newly introduced non-unwind-safe captures too easily.

## Test/Build Signals

Signals include trait-bound compile tests for `catch_unwind`, diagnostics for `&mut T` and interior mutability captures, target-specific builds for atomic cfg combinations, and future/async-iterator delegation tests.

Because many effects are compile-time trait-system behavior, UI tests and rustdoc examples are more important than runtime unit tests. The unsafe pin projections are candidates for targeted tests when wrapper semantics change.
