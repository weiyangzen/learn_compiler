# Research: sources/rust/library/alloc/src/vec/spec_extend.rs

## Purpose

`spec_extend.rs` implements the specialization dispatch used by `Vec::extend`. It selects faster extension strategies for trusted-length iterators, vector `IntoIter`, cloned references, and trivially cloneable slice iterators.

## Important APIs/Data Structures

- `SpecExtend<T, I>` defines `spec_extend(&mut self, iter: I)`.
- The default iterator impl delegates to `Vec::extend_desugared`.
- `TrustedLen` iterators delegate to `Vec::extend_trusted`.
- `IntoIter<T, A2>` appends remaining elements directly with `append_elements`, then forgets and deallocates the source iterator.
- `Iterator<Item = &'a T>` for `T: Clone` delegates through `.cloned()`.
- `slice::Iter<'a, T>` for `T: TrivialClone` appends the source slice directly.

## Control Flow

`Vec::extend` calls `spec_extend` after converting input into an iterator. Specialization first prefers exact-size trusted paths, then concrete vector-iterator and slice-copy paths where available. Direct append paths reserve and copy initialized memory without per-element calls.

## Dependencies

The module uses `core::iter::TrustedLen`, `core::clone::TrivialClone`, `core::slice`, `super::{IntoIter, Vec}`, and `crate::alloc::Allocator`.

## Integration Points

It is included by `mod.rs` under `not(no_global_oom_handling)` and participates in `Extend`, `extend_from_slice`, `SpecFromIterNested`, and collection-from-iterator paths. The `IntoIter` specialization also integrates with vector deallocation ownership.

## Risks

Specializations that bypass per-element moves rely on exact iterator state and initialized slice contents. The `IntoIter` path must not double-drop moved elements or leak the allocation; it transfers elements then explicitly forgets/deallocates the iterator remainder. Overlapping specialization rules can change dispatch if trait bounds are adjusted.

## Test/Build Signals

Signals include `Vec::extend` tests for ordinary iterators, `TrustedLen`, `extend_from_slice`, extension from another vector's `IntoIter`, and panic/drop accounting tests. Performance benchmarks should show reduced overhead for slice and vector extension.
