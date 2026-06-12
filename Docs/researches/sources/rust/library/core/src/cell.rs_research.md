# Research: sources/rust/library/core/src/cell.rs

## Purpose

`cell.rs` implements Rust core's single-threaded interior mutability primitives. It defines `Cell`, `RefCell`, `UnsafeCell`, `SyncUnsafeCell`, borrow guard types, borrow errors, and re-exports `LazyCell` and `OnceCell` from child modules. The file is the foundation for safe interior mutation APIs and the compiler-recognized `UnsafeCell` lang item.

## Important APIs/Data Structures

- `Cell<T>` is a transparent wrapper over `UnsafeCell<T>` for copy/replace-style mutation through shared references. Main APIs include `new`, `set`, `swap`, `replace`, `into_inner`, `get`, `update`, `as_ptr`, `get_mut`, `from_mut`, `take`, `as_slice_of_cells`, `as_array_of_cells`, and unstable `get_cloned`.
- `RefCell<T>` stores `value: UnsafeCell<T>` and `borrow: Cell<BorrowCounter>`, providing dynamic borrow checking via `borrow`, `try_borrow`, `borrow_mut`, `try_borrow_mut`, `replace`, `replace_with`, `swap`, `undo_leak`, and unsafe `try_borrow_unguarded`.
- `Ref<'b, T>` and `RefMut<'b, T>` are borrow guards backed by `NonNull<T>` plus `BorrowRef` or `BorrowRefMut`. They support `map`, `filter_map`, `try_map`, `map_split`, `leak`, and `Display`/`Deref` traits.
- `UnsafeCell<T>` is the `#[lang = "unsafe_cell"]` primitive with `new`, `into_inner`, `get`, `get_mut`, `raw_get`, `from_mut`, and unstable unchecked reference/replacement APIs.
- `SyncUnsafeCell<T>` is an unstable transparent wrapper that permits `Sync` when `T: Sync`, while leaving synchronization responsibilities to callers.
- `BorrowError` and `BorrowMutError` carry runtime borrow-failure diagnostics, optionally including first-borrow locations under `debug_refcell`.
- `CloneFromCell` is an unstable marker trait allowing sound cloning from selected `Cell<T>` shapes.

## Control Flow

`Cell` methods perform direct raw-pointer access through the embedded `UnsafeCell`. Reads require `T: Copy`; replacement and mutation use `mem::replace`, `mem::swap`, or pointer casts. Slice and array conversion methods rely on transparent layout to reinterpret `Cell<[T]>` or `Cell<[T; N]>` as slices or arrays of `Cell<T>`.

`RefCell` maintains a signed borrow counter where `0` is unused, positive values represent shared borrows, and negative values represent mutable borrow guards or split mutable borrows. `try_borrow` asks `BorrowRef::new` to increment the positive count when not mutably borrowed; `try_borrow_mut` asks `BorrowRefMut::new` to move from unused to `-1`. Guard `Drop` implementations decrement or increment the counter back toward unused. Panicking variants call outlined cold panic helpers.

`Ref` and `RefMut` mapping APIs transform the guarded pointer while preserving or splitting borrow state. `map_split` duplicates borrow tracking only after the user closure has produced non-overlapping references. `leak` intentionally forgets borrow state, making the `RefCell` appear permanently borrowed until exclusive access can repair it through `undo_leak`.

`UnsafeCell` exposes raw access and unchecked reference construction. Most safe wrappers in this file rely on `UnsafeCell::get` plus invariants established by type-level `!Sync`, exclusive `&mut`, or `RefCell` borrow counters.

## Dependencies

The file depends on core modules for formatting, comparison, ranges, memory operations, pointer metadata, `NonNull`, marker traits, coercion traits, pin coercion, const panic support, and child modules `cell/lazy.rs` and `cell/once.rs`. It also uses compiler stability attributes, diagnostic items, lang-item attributes, and const-feature gates extensively.

## Integration Points

`Cell`, `RefCell`, `UnsafeCell`, `Ref`, and `RefMut` are public `core::cell` APIs re-exported through `std`. The compiler gives `UnsafeCell` special aliasing semantics through the lang item. `Ref` and `RefMut` participate in unsizing and pin coercions. `LazyCell` and `OnceCell` are integrated through public re-exports, while `debug_refcell` can enrich diagnostics in configured builds.

## Risks

The main risk is unsoundness at raw-pointer and aliasing boundaries. `Cell::swap` must reject partially overlapping cells; `RefCell` counters must avoid overflow/underflow; `map_split` depends on callers returning disjoint references; leaked guards intentionally leave borrow state active; and unsafe `UnsafeCell` APIs push aliasing and data-race obligations to callers. `SyncUnsafeCell` is especially sensitive because it permits shared cross-thread access without providing synchronization itself.

## Test/Build Signals

The file contains extensive doctests, including successful examples and `should_panic` cases for borrow violations and buffer-like misuse. Useful build signals include compiling stable and unstable feature-gated APIs, const-evaluation gates such as `const_cell`, `const_ref_cell`, and `const_convert`, layout/coercion checks for `CoerceUnsized` and `DispatchFromDyn`, and runtime tests that exercise nested shared borrows, exclusive borrows, split guards, leaked guards, and overlapping `Cell::swap` panic behavior.
