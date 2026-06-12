# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlist_basic.rs

## Purpose
This snapshot verifies basic allowlisting of a templated type and a referenced nested/template-associated type. It shows that bindgen keeps `AllowlistMe<T>` and its `AllowlistMe_Inner<T>` dependency.

## Important APIs/data structures
`AllowlistMe<T>` is `#[repr(C)]`, `Debug`, `Copy`, and `Clone`, with a phantom marker using `UnsafeCell<T>`, an integer `foo`, and a `bar: AllowlistMe_Inner<T>`. `AllowlistMe_Inner<T>` carries the same phantom marker and stores `bar: T`.

## Control flow
Both generated `Default` implementations zero-initialize with `MaybeUninit`, `write_bytes`, and `assume_init`. There are no functions or runtime branches beyond this unsafe initialization path.

## Dependencies
The bindings depend on `std::marker::PhantomData`, `std::cell::UnsafeCell`, `std::os::raw::c_int`, and low-level memory APIs.

## Integration points
The file is a golden output for bindgen's allowlist traversal of template dependencies. It exercises Rust's representation of C++ templates through generic structs.

## Risks
The unsafe zeroed default can be unsound for arbitrary `T`; this is typical generated binding behavior but must not be treated as a semantic Rust default. Template dependency omission would make `AllowlistMe<T>` uncompilable.

## Test/build signals
Compilation is the primary signal. The file has no explicit layout assertions, so regressions are detected through snapshot comparison and type-checking.
