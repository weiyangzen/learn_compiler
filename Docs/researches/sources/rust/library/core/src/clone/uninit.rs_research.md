# Research: sources/rust/library/core/src/clone/uninit.rs

## Purpose

`clone/uninit.rs` is the private implementation backend for `CloneToUninit`. It provides a specialization trait that either clones values normally into uninitialized memory or uses byte copying when `TrivialClone` proves that a bitwise copy is equivalent to cloning.

## Important APIs and Data Structures

- `CopySpec` is a private unsafe specialization trait with `clone_one(src, dst)` and `clone_slice(src, dst)`.
- The default `CopySpec for T: Clone` writes `src.clone()` into a single destination and clones slices element by element.
- The specialized `CopySpec for T: TrivialClone` uses `ptr::copy_nonoverlapping` for single values and slices.
- `InitializingSlice<'a, T>` tracks a borrowed `[MaybeUninit<T>]` plus the count of initialized elements.
- `InitializingSlice::push` writes one initialized element and advances the count; its `Drop` impl drops only initialized elements on unwind.

## Control Flow

For ordinary `T: Clone`, `clone_one` calls `ptr::write(dst, src.clone())`, leaving destination initialization to the completed clone. Slice cloning first checks source and destination lengths in debug builds, casts the destination slice to `[MaybeUninit<T>]`, then pushes cloned elements into an `InitializingSlice` guard. If every clone succeeds, the guard is forgotten; if cloning panics, the guard drops only the prefix that was already initialized.

For `T: TrivialClone`, both single-value and slice operations skip element `clone` calls and copy nonoverlapping bytes from source to destination. The same debug length check guards slice misuse in debug builds.

## Dependencies

The file depends on `super::TrivialClone`, `crate::mem::{self, MaybeUninit}`, and `crate::ptr`. It is private to `clone.rs`, and its unsafe APIs inherit the `CloneToUninit` caller obligations from that public trait.

## Integration Points

`clone.rs` calls `CopySpec::clone_one` for sized `T: Clone` and `CopySpec::clone_slice` for `[T]`. The specialization design follows the standard library specialization policy and lets higher-level containers use `CloneToUninit` without manually choosing between cloning and byte copying.

## Risks

The default slice path must never leak initialized elements if a later `clone` panics; `InitializingSlice` is the cleanup boundary. The byte-copy path is only sound if `TrivialClone` is correctly implemented. `ptr::copy_nonoverlapping` requires nonoverlapping, valid, aligned source and destination ranges; those obligations are supplied by the `CloneToUninit` caller contract. Length mismatches are only debug assertions, so release misuse remains undefined behavior.

## Test/Build Signals

Build signals include successful specialization compilation and no coherence conflicts between default and `TrivialClone` impls. Runtime tests should cover single-value clone, slice clone, `TrivialClone` byte-copy fast paths, debug length mismatch diagnostics, and panic-in-the-middle cleanup with a clone type that records drops. Miri is especially relevant for uninitialized memory, alignment, nonoverlap, and partial-initialization behavior.
