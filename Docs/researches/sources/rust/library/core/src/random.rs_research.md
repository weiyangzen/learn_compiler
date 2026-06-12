# Research: sources/rust/library/core/src/random.rs

## Purpose

This file defines an unstable minimal random-value abstraction for `core`: a byte-producing `RandomSource` trait and a `Distribution<T>` trait that samples values from a source. It also provides baseline full-range distributions for booleans and primitive integer types through `RangeFull`.

## Important APIs/data structures

- `pub trait RandomSource` exposes `fill_bytes(&mut self, bytes: &mut [u8])`, the single required source operation.
- `pub trait Distribution<T>` exposes `sample(&self, source: &mut (impl RandomSource + ?Sized)) -> T`, the generic sampling operation.
- `impl<T, DT: Distribution<T>> Distribution<T> for &DT` lets borrowed distributions behave like owned distribution values.
- `impl Distribution<bool> for RangeFull` samples a `u8` from the full range and uses the low bit as a boolean.
- `impl_primitive!` generates `RangeFull` distributions for `u8`, `i8`, `u16`, `i16`, `u32`, `i32`, `u64`, `i64`, `u128`, `i128`, `usize`, and `isize`.

## Control flow

`RandomSource::fill_bytes` is an interface; implementations own the actual randomness. `Distribution::sample` is likewise trait-dispatched. The blanket reference impl just dereferences `self` and forwards `sample`.

Primitive sampling allocates a byte array by calling `(0 as $t).to_ne_bytes()`, fills it through `source.fill_bytes`, then reconstructs the primitive with `<$t>::from_ne_bytes(bytes)`. Boolean sampling delegates to the `u8` full-range distribution and checks `byte & 1 == 1`.

## Dependencies

- Depends only on `crate::ops::RangeFull` inside this file.
- Relies on primitive integer `to_ne_bytes` and `from_ne_bytes` APIs from core.
- The traits are feature-gated under `random` issue `130703`.

## Integration points

- `RangeFull` acts as the built-in distribution for whole primitive domains, matching syntax/concepts like `..`.
- External or future core/std random providers can implement `RandomSource` and use these distribution impls to sample primitive values.
- The design separates source byte generation from value distributions, leaving room for custom distributions without committing to a global RNG.

## Risks

- Primitive sampling uses native-endian byte conversion; this is fine for full-domain integers but is not a stable byte-order interchange format.
- Boolean sampling uses only one bit of a sampled byte and discards the rest, which is allowed by the `RandomSource` contract but may surprise source implementations that track consumption.
- `fill_bytes` explicitly permits multiple small fills to differ from one large fill; consumers must not assume stream-equivalence.
- The API is unstable and minimal; it does not address seeding, cryptographic quality, reproducibility, errors, or bounded integer sampling bias.

## Test/build signals

- Trait and impl stability are guarded by the `random` feature gate, so compile tests should verify gated access.
- Unit/doc tests should exercise delegation through `&DT`, primitive byte filling, and bool low-bit behavior using deterministic `RandomSource` test doubles.
- Build signals are small: this file has no unsafe code and few dependencies, so failures are most likely API/feature-gate or trait-object bound regressions.
