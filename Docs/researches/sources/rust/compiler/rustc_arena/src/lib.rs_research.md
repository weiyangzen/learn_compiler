# Research: sources/rust/compiler/rustc_arena/src/lib.rs

## Purpose

This file implements the `rustc_arena` crate: fast arena allocators that allocate many objects and free them all at arena destruction. It provides `TypedArena<T>` for one type with correct dropping, `DroplessArena` for values that do not need drop glue, and `declare_arena!` for building compiler arena structs with typed and dropless allocation paths.

## Important APIs and Data Structures

- `ArenaChunk<T = u8>` owns raw boxed slice storage of `MaybeUninit<T>` plus an `entries` count used by typed arenas to know how many initialized elements must be dropped.
- `TypedArena<T>` stores bump pointers (`ptr`, `end`) and a `RefCell<Vec<ArenaChunk<T>>>`. It exposes `alloc`, `alloc_from_iter`, and `try_alloc_from_iter`; internally it uses `alloc_raw_slice`, `can_allocate`, `grow`, and `clear_last_chunk`.
- `DroplessArena` stores byte bump pointers (`start`, `end`) and chunk storage. It exposes `alloc_raw`, `alloc`, `alloc_slice`, `alloc_str`, `alloc_from_iter`, and `try_alloc_from_iter`, but requires allocated values not to need drop glue.
- `declare_arena!` generates an `Arena<'tcx>` with one `DroplessArena` and named `TypedArena` fields, plus an `ArenaAllocatable` trait and implementations that route `Copy` values to the dropless arena and selected non-copy types to typed arenas only when `needs_drop::<Self>()` is true.
- Marker structs `IsCopy` and `IsNotCopy` select the generated allocation behavior.
- Constants `PAGE` and `HUGE_PAGE` control chunk growth; `DROPLESS_ALIGNMENT` keeps the dropless bump pointer pointer-aligned.

## Control Flow

`TypedArena::alloc` asserts non-zero-sized `T`, grows if the current chunk is full, writes the object into uninitialized storage, advances `ptr`, and returns a mutable reference. Slice allocation in `TypedArena` first collects into `SmallVec` for reentrancy and panic safety, then reserves raw contiguous storage, copies values into it, clears the source vector length to avoid double drop, and returns the initialized slice. `TypedArena::grow` doubles chunk size up to huge-page scale, records initialized entries for the previous chunk when `T` needs drop, and switches bump pointers to the new chunk. The `Drop` impl destroys initialized elements from the last partial chunk and prior full chunks before boxed storage is deallocated.

`DroplessArena` bumps downward from the end of a byte chunk. `alloc_raw` aligns the requested size and alignment, attempts to subtract from the current end pointer, and grows when there is not enough room. Exact-size iterators get a fast path that writes directly into reserved arena memory; uncertain or fallible iterators collect into `SmallVec` first. Dropless allocation avoids per-object destruction by asserting `!needs_drop::<T>()`.

## Dependencies

The file uses `std::alloc::Layout`, interior mutability via `Cell` and `RefCell`, raw pointer APIs, `MaybeUninit`, `NonNull`, `PhantomData`, memory/drop inspection, slices, comparisons, and `hint::assert_unchecked`. The only external dependency used directly is `smallvec::SmallVec`. The crate requires several unstable features such as `decl_macro`, `dropck_eyepatch`, `never_type`, `rustc_attrs`, and `unwrap_infallible`.

## Integration Points

`TypedArena` and `DroplessArena` are reusable allocation primitives for rustc data structures with compiler-long lifetimes. The generated `Arena<'tcx>` pattern is the main integration point for compiler contexts: callers can write `arena.alloc(value)`, `arena.alloc_slice(...)`, `arena.alloc_str(...)`, or `arena.alloc_from_iter(...)` and let trait dispatch choose the correct backing arena. The crate also exposes test-only coverage through `#[cfg(test)] mod tests`.

## Risks

The implementation is intentionally unsafe and relies on strict invariants: non-zero-sized types for most allocation paths, exact initialization of raw typed slices before drop, correct `entries` tracking for droppable chunks, and no dropless allocation of values that require destructors. Reentrant iterators are explicitly considered; the fast dropless exact-size path is safe only because no drops are needed if iteration panics or yields fewer items. Pointer arithmetic currently uses address differences in places with FIXME notes suggesting further Miri investigation and possible `offset_from` use. `hint::assert_unchecked` depends on maintained alignment invariants. Mutable references are returned from shared arena references, which is accepted for arena allocation but must remain confined to the intended usage pattern.

## Test and Build Signals

The crate root enables `feature(test)` under `cfg(test)` and includes `src/tests.rs`. Tests cover unused arenas, nested allocation, large copy/non-copy allocation loops, clear behavior, and destructor counts. Benchmarks compare arena allocation with boxed allocation and clear-heavy cases. A meaningful build signal is successful compilation on a nightly-capable toolchain because the crate uses unstable features and rustc-specific attributes.
