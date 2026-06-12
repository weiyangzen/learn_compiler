# Research: sources/rust/compiler/rustc_data_structures/src/frozen.rs

## Purpose

`frozen.rs` provides `Frozen<T>`, a wrapper for values that become immutable after construction while still allowing controlled unsafe mutation during setup or through explicit escape hatches.

## Important APIs/Data Structures

- `Frozen<T>(T)` derives `Debug` and `Clone`.
- `Frozen::new` wraps a value.
- `Frozen::into_inner` consumes the wrapper.
- `Frozen::unsafe_mut` returns `&mut T` under an explicit unsafe contract.
- `Deref` exposes shared access to `T`.

## Control Flow

Callers construct the wrapper around a value and then generally access it through `Deref`. If mutation is required, `unsafe_mut` lets callers obtain mutable access while promising not to violate invariants expected by other shared readers. Consuming the wrapper returns the original value.

## Dependencies

The file depends only on standard `Deref` traits and derives.

## Integration Points

It is a lightweight utility for rustc data structures that want to communicate a phase boundary: mutable during construction, frozen during use.

## Risks

The name does not enforce immutability at the type-system level because `unsafe_mut` exists. Misuse can invalidate caches or aliasing assumptions held by code that sees only shared `Frozen<T>` references.

## Test/Build Signals

Build signals are simple. Tests should cover construction, deref access, cloning, consuming, and document the unsafe mutation contract rather than trying to make it safe.
