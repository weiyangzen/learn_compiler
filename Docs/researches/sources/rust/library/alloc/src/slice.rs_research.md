# Research: sources/rust/library/alloc/src/slice.rs

## Purpose

This file provides the allocation-dependent extension layer for Rust slice primitives in `alloc`. It re-exports the core slice iterator/indexing/raw-slice APIs, then adds operations that need heap allocation or `Vec`/`Box`: stable sorting, slice-to-`Vec` cloning, boxed-slice-to-vector conversion, slice repetition, ASCII byte case-copy helpers, and slice concatenation/join traits. The file is the bridge between `core::slice`'s allocation-free slice model and `alloc`'s owned containers.

## Important APIs and Data Structures

- Re-exports from `core::slice`: iterator families such as `Iter`, `IterMut`, `Chunks`, `Windows`, split/r-split variants, raw slice constructors, `SliceIndex`, grouping, ASCII escaping, and unstable range helpers.
- Inherent `[T]` methods:
  - `sort`, `sort_by`, and `sort_by_key` call the local `stable_sort` wrapper around `core::slice::sort::stable`.
  - `sort_by_cached_key` builds a temporary `Vec<(K, index)>`, sorts by cached keys, then applies the permutation with swaps.
  - `to_vec` and `to_vec_in` clone a slice into a `Vec`, specializing trivial clones to raw pointer copies.
  - `into_vec` converts `Box<[T], A>` to `Vec<T, A>` without copying.
  - `repeat`, `concat`, `join`, and deprecated `connect` allocate and return repeated or flattened data.
- Inherent `[u8]` methods `to_ascii_uppercase` and `to_ascii_lowercase` clone to a `Vec<u8>` and mutate the clone with core byte-slice ASCII methods.
- Traits `Concat<Item>` and `Join<Separator>` abstract the output type for `[T]::concat` and `[T]::join`. Local impls produce `Vec<T>` for borrowed slices and are complemented by `str.rs` for `String` outputs.
- `SpecCloneIntoVec<T, A>` is a crate-public specialization helper used by slice `ToOwned` and vector clone paths.
- `sort::stable::BufGuard<T> for Vec<T>` lets core stable sort use `Vec<T>` as its temporary buffer owner.

## Control Flow

Stable sort methods all normalize user-facing comparison forms into an `is_less` predicate and call `stable_sort`, which delegates to `sort::stable::sort::<T, F, Vec<T>>`. The allocation behavior is therefore owned by the core stable sort implementation, while this file supplies the `Vec` buffer adapter.

`sort_by_cached_key` computes keys once, stores original indices in the smallest useful integer representation (`u32` when smaller than `usize` and the slice length fits), sorts those pairs, and walks cycles by swapping elements into sorted order. The indexed key tuples make the unstable tuple sort stable relative to original positions because every tuple is unique.

`to_vec_in` uses specialization. The generic path allocates a vector, writes cloned elements into spare capacity, and uses a `DropGuard` to set the vector length to the initialized prefix if cloning panics. The `TrivialClone` path skips element-by-element cloning and copies bytes directly with `copy_to_nonoverlapping`, then sets the final length.

`repeat` first checks `self.len() * n` for overflow, extends the first copy, repeatedly doubles initialized contents using raw copies, then copies the needed remainder from the already-built prefix. `concat`/`join` dispatch through the traits; concrete `Vec<T>` impls precompute capacity, append the first element without a separator, and append separator plus subsequent slices.

## Dependencies

- `core::slice` supplies the underlying slice APIs, range/index types, iterator types, and stable sort internals.
- `core::clone::TrivialClone`, `core::mem::MaybeUninit`, and `core::ptr` support optimized clone/copy paths and uninitialized-vector initialization.
- `crate::vec::Vec`, `crate::boxed::Box`, `crate::alloc::{Allocator, Global}`, and `crate::borrow::ToOwned` provide the allocation and ownership layer.
- Conditional `cfg(not(no_global_oom_handling))` gates APIs that allocate with the global allocator or need OOM behavior.

## Integration Points

- `str.rs` imports `Concat`, `Join`, and `SliceIndex`; its string join/concat impls share the generic slice flattening surface while returning `String`.
- `string.rs` depends on `crate::slice::range`, `SliceIndex`, and raw slice helpers for `String` indexing, range validation, and in-place mutation.
- `Vec<T>` implements `Borrow<[T]>` and `BorrowMut<[T]>` here, allowing generic slice concat/join code and other APIs to treat vectors as borrowed slices.
- `ToOwned for [T]` defines the canonical owned representation of a slice as `Vec<T>` and reuses `SpecCloneIntoVec` for efficient `clone_into`.
- The `BufGuard` impl is a private but critical integration between `alloc::Vec` and `core`'s stable sorting implementation.

## Risks

- Unsafe length management in `to_vec_in`, `repeat`, `into_vec`, and the stable-sort buffer adapter must keep initialized length synchronized with actual initialized elements, especially during panics.
- `sort_by_cached_key` relies on index-cycle logic; incorrect handling would silently permute elements wrongly while preserving memory safety.
- Capacity arithmetic must detect overflow before allocation or raw copying; `repeat` uses `checked_mul`, while concat/join capacity sums rely on `Vec` reservation behavior and ordinary `usize` arithmetic in some impls.
- The slice concat traits are unstable and intentionally generic; overlapping or ambiguous `Borrow` impls can affect trait selection and capacity assumptions.
- Many APIs disappear under `no_global_oom_handling`, so callers must not assume allocation-backed slice extensions are always present.

## Test/Build Signals

- The file is standard-library code with extensive rustdoc examples covering sort behavior, clone/copy conversion, repetition, join/concat, and ASCII case-copy helpers.
- Build-sensitive attributes include `#[stable]`, `#[unstable]`, `#[rustc_allow_incoherent_impl]`, specialization via `default fn`, and `cfg(not(no_global_oom_handling))`; compile checks for feature gating and lang item coherence are important.
- Runtime test signals should stress panic safety in cloning and sorting, overflow in `repeat`, stable ordering in sort variants, empty and singleton join/concat cases, allocator-aware `to_vec_in`/`into_vec`, and ASCII-only behavior for `[u8]` case conversion.
