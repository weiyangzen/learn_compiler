# Research: sources/rust/compiler/rustc_codegen_gcc/example/arbitrary_self_types_pointers_and_wrappers.rs

## Purpose

This example checks codegen for arbitrary self types using custom pointer and wrapper types around trait objects. It is adapted from rustc run-pass coverage.

## Important APIs and Data Structures

- `Ptr<T>` wraps `Box<T>` and implements `Deref`, `CoerceUnsized`, and `DispatchFromDyn`.
- `Wrapper<T>` wraps `T` and implements the same coercion traits where applicable.
- `Trait` defines methods with receivers `Ptr<Wrapper<Self>>`, `Wrapper<Ptr<Self>>`, and `Wrapper<Ptr<Wrapper<Self>>>`.
- The `i32` implementation dereferences through the wrappers to recover the stored integer.

## Control Flow

`main()` constructs concrete wrapped `i32` values, coerces them to corresponding `dyn Trait` receiver shapes, calls each arbitrary-self method, and asserts that the returned value matches the original integer.

## Dependencies

The file depends on nightly `arbitrary_self_types`, `unsize`, `coerce_unsized`, `dispatch_from_dyn`, and `rustc_attrs`, plus `std::ops` and `std::marker` traits.

## Integration Points

`std_tests` in the build system compiles and runs this file. It exercises vtable dispatch, unsizing coercions, custom receiver lowering, boxed pointer layout, and trait object ABI in the GCC backend.

## Risks

The test relies on unstable trait/coercion behavior and may need updates when arbitrary-self-type rules evolve. Backend issues can appear as incorrect receiver adjustment, broken vtable calls, or wrong dereference codegen through nested wrappers.

## Test and Build Signals

Signals include successful compilation on a nightly-compatible toolchain and all three `assert_eq!` checks passing at runtime.
