# Research: sources/rust/library/std/src/random.rs

## Purpose

`random.rs` provides the unstable `std::random` facade. It re-exports core random traits and distributions, defines the standard default random source, and offers a convenience `random` function that samples a distribution from system randomness.

## Important APIs and Data Structures

- `pub use core::random::*` exposes the unstable core random API surface.
- `DefaultRandomSource` implements `RandomSource` by filling byte slices through `crate::sys::random::fill_bytes`.
- `random<T>(dist: impl Distribution<T>) -> T` samples from a distribution using a temporary `DefaultRandomSource`.

## Control Flow

Callers either create `DefaultRandomSource` and pass it into distribution sampling or call `random(dist)`. The default source delegates directly to the platform random backend; distribution logic remains in `core::random`.

## Dependencies

The file depends on `core::random` traits and `crate::sys::random` for OS entropy. Its documentation enumerates target backends such as `getrandom`, `/dev/urandom`, `ProcessPrng`, Apple CCRandom, `arc4random_buf`, WASI `random_get`, and embedded/TEE-specific providers.

## Integration Points

This module is the std-level bridge between core distribution abstractions and OS randomness. It integrates with platform-specific `sys::random` implementations and is exposed as unstable `std::random` under feature `random`.

## Risks

Security properties depend entirely on platform backend behavior, initialization, and fork/reseed semantics. The API is unstable, so trait shapes and source selection can change. Using system entropy for large non-security workloads may be slow compared with a seeded PRNG.

## Test and Build Signals

Build signals include successful compilation of the unstable `random` feature and all target `sys::random` backends. Functional signals include distribution doctests, successful `fill_bytes` calls on supported platforms, and target-specific entropy tests where available.
