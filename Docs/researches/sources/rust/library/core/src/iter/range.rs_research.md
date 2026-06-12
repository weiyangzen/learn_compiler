# Research: sources/rust/library/core/src/iter/range.rs

## Purpose
This file supplies the iterator implementations for Rust range syntax in `core`: `Range<A>`, `RangeFrom<A>`, and `RangeInclusive<A>`. It also defines the unstable `Step` trait, which gives a type the successor, predecessor, and distance operations needed for range iteration.

## Important APIs/data structures
- `Step`: unstable const trait requiring `Clone + PartialOrd`, with `steps_between`, checked/unchecked `forward`, and checked/unchecked `backward`.
- `TrustedStep`: marked unsafe for scalar types whose `Step` invariants are trusted by `TrustedLen` and random-access optimizations.
- Macro-generated `Step` impls cover signed/unsigned integers, `NonZero` unsigned integers, `char`, ASCII `Char`, `Ipv4Addr`, and `Ipv6Addr`.
- `RangeIteratorImpl` and `RangeInclusiveIteratorImpl`: specialization traits that provide default `Step` paths and faster `TrustedStep` paths.
- Iterator impls expose optimized `next`, `nth`, `advance_by`, `next_back`, `nth_back`, `advance_back_by`, `try_fold`, `try_rfold`, `count`, `min`, `max`, and `is_sorted` behavior.

## Control flow
`Range<A>` is empty when `start >= end`; otherwise `next` returns the old `start` and advances it by one, while `next_back` decrements `end` and returns the new end. `nth`/`nth_back` jump with checked stepping and exhaust the range when the requested element is unavailable. `RangeFrom<A>` always returns the current start and advances it, advertising an unbounded size hint. `RangeInclusive<A>` also tracks an `exhausted` flag; when `start == end`, the last element is yielded once and the flag is set.

## Dependencies
The file depends on iterator marker traits from the surrounding module (`FusedIterator`, `TrustedLen`, `TrustedRandomAccess`, `TrustedRandomAccessNoCoerce`, `TrustedStep`), scalar support from `ascii`, `net`, `num::NonZero`, and `ops::{Range, RangeFrom, RangeInclusive, Try}`. It uses `mem::replace` to move range endpoints while preserving ownership.

## Integration points
This is the bridge between `core::ops` range structs and the `Iterator` ecosystem. `ExactSizeIterator` and `TrustedRandomAccess` are implemented only for selected scalar ranges where exact `usize` length is representable. `TrustedLen` depends on `TrustedStep` invariants and is consumed by collection code for allocation and unchecked extension fast paths.

## Risks
The central risk is unsound `Step` behavior: wrong `steps_between` or unchecked stepping can break `TrustedLen` and random-access safety. Inclusive ranges are especially sensitive to `usize` overflow because their length is `steps + 1`. Platform pointer width changes which integer ranges can be exact-sized. Historical compatibility keeps some exact-size impls that are documented as wrong on 16-bit platforms.

## Test/build signals
Build signals should include `core` tests for integer, `NonZero`, `char`, ASCII, and IP ranges; forward/backward iteration parity; `nth` and `advance_by` exhaustion residuals; inclusive single-element behavior; and size-hint/count overflow cases. Miri or UB-focused tests are relevant for unchecked `TrustedStep` paths and `TrustedRandomAccess` indexing contracts.
