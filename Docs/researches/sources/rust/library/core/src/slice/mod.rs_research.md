# Research: sources/rust/library/core/src/slice/mod.rs

## Purpose
`slice/mod.rs` is the main implementation and public surface for Rust slice functionality in `core`. It wires together slice submodules, re-exports iterator/raw/indexing types, and implements the inherent methods on `[T]` plus related traits and specializations.

## Important APIs/Data Structures
- Module exports include `memchr`, `sort`, `SliceIndex`, iterator types (`Iter`, `IterMut`, `Chunks`, `Windows`, `Split`, `RSplit`, `ArrayWindows`, and related variants), and raw constructors (`from_raw_parts`, `from_raw_parts_mut`, `from_ref`, `from_mut`, pointer-range constructors).
- `impl<T> [T]` contains the core slice API: length/emptiness, first/last access, chunk and array views, indexing, raw pointers and pointer ranges, swapping/reversing, iteration, windowing, chunking, splitting, searching, sorting/selecting, dedup partitioning, rotation, shifting, filling, copying/cloning, alignment views, SIMD views, sortedness checks, partition point, split-off helpers, disjoint mutable access, and pointer-offset helpers.
- Specialized impls cover `[MaybeUninit<T>]`, `[[T; N]]`, `[f32]`, and `[f64]`.
- `SlicePattern` abstracts strip/trim prefix/suffix patterns for slices and arrays.
- `GetDisjointMutError` and unsafe `GetDisjointMutIndex` support checked and unchecked acquisition of multiple disjoint mutable subslices/elements.

## Control Flow
Many safe APIs are thin checked wrappers around unsafe primitives. For example, `split_at` and `split_at_mut` call checked variants and panic on out-of-range indices; checked variants call unchecked split functions after bounds validation; unchecked functions rebuild slices with `from_raw_parts` or `from_raw_parts_mut`. Chunk-to-array methods similarly validate size and divisibility before casting slice pointers to array slice pointers.

Iterator-producing methods mostly construct iterator structs from `slice::iter`. Search and ordering methods use straightforward loops or binary-search partitioning, while sort/select methods delegate to the `sort` submodule. Mutation methods split between pointer-level operations (`swap`, `reverse`, `copy_from_slice`, `copy_within`, alignment conversions) and element-level operations (`fill`, `fill_with`, clone specialization).

## Dependencies
- Internal slice submodules: `ascii`, `cmp`, `index`, `iter`, `raw`, `rotate`, `specialize`, `memchr`, and `sort`.
- Core facilities: `ptr`, `mem`, `MaybeUninit`, `NonZero`, `Ordering`, range types, const panic support, SIMD types, UB precondition checks, intrinsics such as `exact_div` and `unchecked_sub`, and formatting traits.
- Sorting and selection delegate to `slice::sort`; rotation delegates to `slice::rotate`; indexing delegates to `SliceIndex`; raw slice reconstruction delegates to `slice::raw`.
- Stability and const-stability attributes are part of the API contract and gate many methods independently.

## Integration Points
- This file is the central integration point between language-level slice syntax and library-level behavior exposed through `[T]` methods.
- Public methods such as `iter`, `split`, `chunks`, and `array_windows` instantiate iterator types generated in `slice::iter` and its macros.
- `from_raw_parts` and `from_raw_parts_mut` are re-exported from `raw.rs` and used internally for unsafe slice reconstruction.
- `memchr` is exposed as hidden unstable internals for core/std consumers.
- The sort, rotate, SIMD, `MaybeUninit`, and array-flattening sections connect the generic slice API to specialized algorithms and layout-sensitive operations.

## Risks
- The file contains many unsafe blocks whose soundness depends on exact bounds checks, aliasing guarantees, alignment, initialized memory, and single-allocation slice rules.
- Const-stable methods must preserve both compile-time and runtime semantics; replacing lower-level constructs with simpler APIs may be blocked by current const limitations.
- Mutable split, disjoint access, and iterator creation must not create overlapping `&mut` references.
- Layout casts for array chunks, SIMD views, `MaybeUninit`, and flattened arrays depend on size, alignment, and nonzero chunk constraints.
- Since this file defines widely used stable APIs, small behavioral or panic-message changes can affect broad test suites and downstream compatibility.

## Test/Build Signals
- There are no local unit tests in this file; behavior is validated by the Rust library test suite, doctests embedded in method documentation, compile-fail/const tests, Miri, and codegen tests.
- Important signals include successful `core` builds across pointer widths and targets, because pointer arithmetic, alignment, and `usize` sizing affect multiple methods.
- API stability attributes (`#[stable]`, `#[unstable]`, `#[rustc_const_stable]`, and diagnostic items) must remain coherent with compiler feature gates.
- High-value regression areas are out-of-bounds panics, zero-sized types, zero-length slices, aliasing in mutable methods, sort/select correctness, and const-evaluable slice operations.
