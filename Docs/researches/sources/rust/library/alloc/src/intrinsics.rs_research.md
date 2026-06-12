# Research: sources/rust/library/alloc/src/intrinsics.rs

## Purpose

This file declares alloc-specific compiler intrinsics that cannot live in `core` because they mention alloc-owned types. The only intrinsic here, `write_box_via_move`, supports efficient `vec!` construction without extra copies, inference changes, or user-expression unsafe wrapping.

## Important APIs/Data Structures

- `write_box_via_move<T>(b: Box<MaybeUninit<T>>, x: T) -> Box<MaybeUninit<T>>` is marked `#[rustc_intrinsic]`.
- The intrinsic receives a boxed uninitialized slot and a value, writes the value by move into the box, and returns the same box type.
- It uses `core::mem::MaybeUninit` and `crate::boxed::Box`.

## Control Flow

There is no Rust body; the compiler provides the intrinsic implementation. Callers create `Box<MaybeUninit<T>>`, pass the value to be moved, and receive the box with initialized contents while its static type remains `Box<MaybeUninit<T>>`.

The comment explains the control-flow constraint from the caller side: `vec!` needs a call-chain expression that avoids introducing `let` bindings, extra copies, or an unsafe block around user-provided expressions.

## Dependencies

- Depends on compiler support for `#[rustc_intrinsic]`.
- Depends on `Box` from `alloc` and `MaybeUninit` from `core`.
- Used by `sources/rust/library/alloc/src/macros.rs` in the list form of `vec!`.

## Integration Points

- `vec![a, b, c]` expands through the `vec!` macro to allocate an uninitialized boxed array, write the array by move via this intrinsic, and convert the box into a vector.
- The intrinsic is marked under unstable `liballoc_internals`; it is not a general public API.

## Risks

- The correctness contract is compiler-defined and not visible in this Rust declaration. Any mismatch between macro expansion assumptions and intrinsic behavior would affect `vec!` construction.
- The intrinsic exists to preserve temporary lifetimes, coercions, and debug-build stack behavior. Replacing it with normal Rust helper code risks inference regressions or additional copies.
- Because it writes into `MaybeUninit`, callers must ensure the returned allocation is only treated as initialized through a sound conversion path.

## Test/Build Signals

- Build succeeds only if the compiler recognizes `write_box_via_move` as a valid rustc intrinsic.
- The primary behavioral signal is the `vec!` macro test surface, especially tests named in the macro comments such as rvalue scope, coercion, and autoderef behavior.
- Debug-build stack usage for large `vec![...]` expressions is an important non-functional signal implied by the comments.
