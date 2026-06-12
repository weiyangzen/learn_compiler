# Research: sources/rust/compiler/rustc_codegen_gcc/example/mini_core.rs

## Purpose

`mini_core.rs` is a minimal no-core substitute used by the backend's small examples. It defines enough language items, traits, intrinsics, panic hooks, allocation wrappers, and libc bindings to compile and run no-core tests without depending on the real `core` crate.

## Important APIs and Data Structures

- Language items include `Sized`, `Copy`, `Sync`, `Freeze`, `Pointee`, `Unsize`, `CoerceUnsized`, `DispatchFromDyn`, `FnOnce`, `FnMut`, `Drop`, `Deref`, `Index`, `VaList`, and panic-related items.
- `Option`, `PhantomData`, `NonNull`, `Unique`, `Box`, `ManuallyDrop`, and `MaybeUninit` provide minimal core data structures.
- `intrinsics` declares compiler intrinsics such as `abort`, `size_of`, `align_of`, `copy`, `transmute`, `ctlz_nonzero`, `needs_drop`, `bitreverse`, `bswap`, `write_bytes`, and `unreachable`.
- `libc` declares C functions used by examples.

## Control Flow

The file mostly defines types and traits. Runtime paths include panic handlers printing through libc and aborting, `Box::new` allocating with `malloc` and copying bytes, `Drop for Box` freeing memory, array/slice indexing, and `get_tls()` reading a thread-local static.

## Dependencies

The file depends on many unstable compiler features, `#![no_core]`, lang-item names expected by rustc, built-in macros, pattern types, and C library functions. It intentionally mirrors only the subset of `core` needed by local examples.

## Integration Points

`mini_tests` compiles this file as `mini_core` before compiling `example.rs` and `mini_core_hello_world.rs`. Other examples import its traits, intrinsics, allocation wrappers, and libc bindings.

## Risks

Because this is a hand-rolled core subset, it can diverge from current rustc language-item requirements. Unsafe allocation and pointer conversions are intentionally minimal and not production-grade. Missing trait impls or lang items show up as compile failures when examples evolve.

## Test and Build Signals

Signals include successful compilation as both `lib` and, when host equals target, `dylib`; successful downstream compilation of no-core examples; and runtime success of `mini_core_hello_world`, which exercises many definitions here.
