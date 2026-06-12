# Research: sources/rust/library/core/src/mem/maybe_uninit.rs

## Purpose

This file implements `MaybeUninit<T>`, the core wrapper for handling possibly uninitialized memory without violating Rust's validity rules for `T`.

## Important APIs/Data Structures

- `pub union MaybeUninit<T> { uninit: (), value: ManuallyDrop<T> }` is a stable lang item with the same size, alignment, and ABI as `T`.
- Constructors: `new`, `uninit`, and `zeroed`.
- Single-value operations: `write`, `as_ptr`, `as_mut_ptr`, unsafe `assume_init`, `assume_init_read`, `assume_init_drop`, `assume_init_ref`, `assume_init_mut`, `array_assume_init`, `as_bytes`, and `as_bytes_mut`.
- Slice operations on `[MaybeUninit<T>]`: `write_copy_of_slice`, `write_clone_of_slice`, unstable fill helpers `write_filled`, `write_with`, `write_iter`, byte views, and unsafe slice `assume_init_*` methods.
- Array transposition APIs convert between `MaybeUninit<[T; N]>` and `[MaybeUninit<T>; N]`, with stable `From`, `AsRef`, and `AsMut` impls.
- Internal `Guard<'a, T>` drops the initialized prefix during panics in clone/fill operations.
- Internal specialization trait `SpecFill<T>` optimizes filling for `TrivialClone`.

## Control Flow

Basic construction writes either the `value` union field or the `uninit` unit field. `zeroed` creates uninitialized storage and writes zero bytes through the raw pointer. `write` overwrites without dropping and returns an initialized `&mut T`. The unsafe `assume_init*` family converts raw pointers or `ManuallyDrop` contents into initialized references/values only under caller guarantees. Slice clone/fill helpers create a `Guard`, increment `initialized` after each successful write, and `forget` the guard on success; if cloning or generation panics, the guard drops only the initialized prefix.

## Dependencies

The file depends on `type_name`, `TrivialClone`, `Destruct`, `ManuallyDrop`, `fmt`, `intrinsics`, `ptr`, and `slice`. It also calls sibling `mem` helpers such as `forget`, `size_of_val`, and `transmute`. `DisplayBuffer` in `core::net` uses the slice APIs to accumulate UTF-8 bytes.

## Integration Points

`mem/mod.rs` re-exports `MaybeUninit`, and several `mem` functions are phrased in terms of it or recommend it over deprecated `uninitialized`. Vec spare-capacity patterns, out-pointers, array initialization, and byte-level APIs depend on these methods. The lang item is used by compiler transformations such as coroutine storage and by rustc's understanding that `MaybeUninit<T>` permits invalid/uninitialized representations.

## Risks

The core risk is calling `assume_init`, `assume_init_ref`, `assume_init_mut`, or drop helpers before full initialization and before all `T` invariants hold. `zeroed` is only valid for types where all-zero is a valid representation. `write` leaks previous initialized contents by design. Slice fill/clone code must keep guard accounting exact to avoid leaks or double drops during panics. Byte views expose padding as `MaybeUninit<u8>` because padding may remain uninitialized.

## Test/Build Signals

Signals include libcore tests for all constructors and assume-init variants, Miri tests for uninitialized/invalid-value UB, panic tests for `write_clone_of_slice`, `write_filled`, `write_with`, and `write_iter`, const-eval tests for const-stable methods, layout/ABI tests, array transpose tests, and doctests for out-pointers and partial array initialization.
