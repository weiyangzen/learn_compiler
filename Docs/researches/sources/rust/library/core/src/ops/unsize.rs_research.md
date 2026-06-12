# Research: sources/rust/library/core/src/ops/unsize.rs

## Purpose

`unsize.rs` defines traits used by compiler-supported unsizing coercions and dyn-dispatch receiver validation. These traits describe when pointer-like wrappers can coerce their pointee from a sized or concrete type to an unsized target such as a slice or trait object.

## Important APIs/Data Structures

- `CoerceUnsized<T>` lang-item trait, implemented for pointer and pointer-wrapper coercions.
- Built-in impls for `&mut T`, `&T`, `*mut T`, and `*const T` coercing through `T: Unsize<U>`.
- `DispatchFromDyn<T>` lang-item trait for receivers that can be dispatched from a dyn object receiver to a concrete receiver.
- Built-in `DispatchFromDyn` impls for shared references, mutable references, const raw pointers, and mut raw pointers.

## Control Flow

The traits are marker traits with no methods. Type checking proves an allowed coercion by finding a `CoerceUnsized` impl from the source pointer-like type to the target pointer-like type, backed by `Unsize` on the pointee. The builtin impl matrix covers reference-to-reference, mutable-to-shared, reference-to-raw, and raw-pointer unsizing.

`DispatchFromDyn` similarly has no runtime method. It tells dyn-compatibility checking that a method receiver can be transformed during dynamic dispatch. The compiler hard-wires the actual wide-to-narrow receiver conversion and uses the trait only as a proof obligation.

## Dependencies

The file depends on `crate::marker::{PointeeSized, Unsize}`. It also depends on compiler layout checks for custom wrapper impls, lang-item recognition, dyn-compatibility rules, and pointer metadata generation for DST coercions.

## Integration Points

`ops::mod.rs` reexports both traits behind their unstable features. Smart pointer types in core/alloc can implement these traits to support coercions such as `Ptr<T>` to `Ptr<dyn Trait>` or `Ptr<[T; N]>` to `Ptr<[T]>`. Trait-object method checking uses `DispatchFromDyn` when arbitrary receiver types are involved.

## Risks

These marker impls encode layout and pointer-metadata safety. Incorrect custom impls could reinterpret non-pointer fields, drop metadata, or allow invalid dyn receiver dispatch. The compiler enforces strict structural rules for wrapper impls, and those rules must stay synchronized with the documentation here. Mutability-changing coercions, especially `&mut T` to `&U` or raw pointers, must preserve Rust aliasing and variance expectations.

## Test/Build Signals

Signals include compile tests for reference and raw-pointer unsizing, custom smart pointer `CoerceUnsized` impl acceptance and rejection, trait object receiver dispatch with `DispatchFromDyn`, and UI tests for invalid wrapper layouts. Build coverage should verify lang-item discovery and feature gates for `coerce_unsized`, `unsize`, and `dispatch_from_dyn`.
