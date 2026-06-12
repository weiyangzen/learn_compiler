# Research: sources/rust/library/alloctests/testing/crash_test.rs

## Purpose
Provides small test objects that count clone, drop, and query events and can deliberately panic in those operations. Collection tests use them to verify panic safety, leak behavior, and ordering cleanup.

## Important APIs/Data Structures
`CrashTestDummy` stores an `id` plus `AtomicUsize` counters. `Instance<'a>` references its origin and carries a `Panic` mode. The `Panic` enum has `Never`, `InClone`, `InDrop`, and `InQuery`. Trait implementations cover `Clone`, `Drop`, `Ord`, `PartialOrd`, `Eq`, and `PartialEq`.

## Control Flow
A test creates a dummy with `new`, spawns instances with a chosen panic mode, then runs a collection operation. `Clone`, `Drop`, or `query` increments the appropriate counter and optionally panics. Ordering compares only the origin id so instances can be sorted or stored in ordered maps.

## Dependencies
Uses `std::sync::atomic` with `SeqCst`, `std::cmp::Ordering`, and `Debug`. It is self-contained and exported through the `testing` module.

## Integration Points
Used by panic-safety tests such as binary heap operations. It supplies deterministic observation of destructor and clone behavior across unwinding paths.

## Risks
Tests using `Panic::InDrop` require unwinding support and can abort on panic=abort configurations. Atomic counters are conservative but may hide assumptions about single-threaded tests. Equality by id means distinct instances with the same id compare equal.

## Test/Build Signals
Signal comes from downstream assertions on `cloned`, `dropped`, and `queried` counts and from successful `catch_unwind` handling. Build requires normal trait coherence and panic strategy-compatible tests.
