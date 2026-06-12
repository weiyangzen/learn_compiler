# Research: sources/rust/library/alloctests/tests/sync.rs

## Purpose

This file tests allocation-backed synchronization pointer types, primarily `Arc` and `Weak`. It covers reference counts, raw-pointer round trips, copy-on-write behavior, unsized conversions, cyclic construction, downcasting, allocator retention, thread races, and drop behavior.

## Important APIs/data structures

- `Canary(*mut AtomicUsize)` increments a counter on drop, letting tests verify that `Arc` drops the payload exactly once.
- `AllocCanary<'a>` implements `Allocator`, increments a counter on clone/construction, and decrements on drop to detect leaked allocator state in allocator-parameterized `Arc` paths.
- Core APIs under test include `Arc::new`, `clone`, `downgrade`, `get_mut`, `make_mut`, `try_unwrap`, `into_inner`, `into_raw`, `from_raw`, `ptr_eq`, `strong_count`, `weak_count`, `new_cyclic`, `from`, `downcast`, `downcast_unchecked`, `assume_init`, and `new_zeroed_slice_in`.
- `Weak` APIs include `new`, `upgrade`, `clone`, `into_raw`, `from_raw`, `ptr_eq`, `strong_count`, and `weak_count`.
- Threaded tests use `std::thread`, `std::sync::mpsc::channel`, `Mutex`, and atomics.

## Control flow

The early tests validate sharing across threads, mutability only under uniqueness, weak and strong count transitions, and `try_unwrap`/`into_inner` behavior. Raw-pointer tests convert `Arc` and `Weak` values to raw pointers and back, including unsized `str` and trait-object payloads. Copy-on-write tests clone arcs and verify `make_mut` either detaches or invalidates weak references as specified. Later tests cover drop canaries, formatting, unsized slices and `CStr`, conversions from owned values, boxes, slices, vectors, trait objects, `Any` downcasting, array conversion, cyclic construction, a Miri-only drop race, and allocator leak checks.

## Dependencies

The file imports `alloc::sync::*`, allocator traits and layouts, `Any`, `MaybeUninit`, `Option::None`, `NonNull`, `Mutex`, atomics, channels, and threads. Some tests depend on `std::fmt::Display`, `ToString`, `Debug`, and C string literals. Platform gates skip thread-dependent tests on Emscripten or WASI where needed, and a race detector case is Miri-only.

## Integration points

The suite is tightly integrated with `Arc` internals through raw-pointer APIs, allocator parameters, unsized coercions, and cyclic allocation initialization. It also integrates with the test runtime's thread support and Miri's Stacked Borrows model for one historical race regression. The allocator leak test verifies that downcast and initialization transformations do not forget custom allocator values.

## Risks

Raw-pointer round trips rely on exact pairing of `into_raw` with `from_raw`; incorrect edits could introduce leaks or double frees in tests themselves. Threaded race tests can be nondeterministic and are gated on targets without threads. The `Canary` uses a raw pointer to an atomic counter, so its correctness assumes the counter outlives the payload. Allocator-parameterized tests require the unstable allocator API behavior expected by this Rust test tree.

## Test/build signals

The file consists of standard `#[test]` cases. Thread-sensitive tests use `#[cfg_attr(target_os = "emscripten", ignore)]` or `#[cfg_attr(any(target_os = "emscripten", target_os = "wasi"), ignore)]`; the dereferenceable race regression is `#[cfg(miri)]`. Passing tests signal correct `Arc`/`Weak` reference-count, raw-pointer, unsized, cyclic, and allocator behavior.
