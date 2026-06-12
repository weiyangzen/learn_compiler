# Research: sources/rust/library/core/src/intrinsics/bounds.rs

## Purpose

`intrinsics/bounds.rs` defines marker traits used to constrain intrinsic generic parameters to type families that rustc can actually support.

## Important APIs and Data Structures

- Unsafe trait `BuiltinDeref` marks references and raw pointers and exposes associated `Pointee`.
- `ChangePointee<U>` maps a pointer/reference type to the same pointer kind with a different pointee.
- Unsafe trait `FloatPrimitive` marks built-in float types.
- Implementations cover `&T`, `&mut T`, `*const T`, `*mut T`, and `f16`, `f32`, `f64`, `f128`.

## Control Flow

There is no runtime control flow. The traits exist so intrinsic declarations can express bounds that reject nonsensical types at type-checking time.

## Dependencies

The file depends on `crate::marker::PointeeSized` and primitive float types.

## Integration Points

These bounds are used by the broader `core::intrinsics` module for operations such as pointer/pointee transformations and float-specific intrinsics.

## Risks

The unsafe marker traits must only be implemented for real built-in pointer/reference or float primitives. Incorrect implementations would let intrinsic fallback or compiler code assume invalid layout/operation semantics.

## Test and Build Signals

Signals include compiletests for intrinsic type bounds, rejection of unsupported generic types, and successful builds for all primitive float and pointer/reference variants.
