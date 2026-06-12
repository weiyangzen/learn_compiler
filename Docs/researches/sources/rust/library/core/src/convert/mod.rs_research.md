# Research: sources/rust/library/core/src/convert/mod.rs

## Purpose

`convert/mod.rs` defines Rust's core conversion traits and generic conversion glue. It covers cheap reference conversions, infallible value conversions, fallible value conversions, the identity function, numeric conversion submodule export, and the uninhabited `Infallible` error type.

## Important APIs and Data Structures

- `identity<T>(x: T) -> T` is a const identity function that preserves the exact input type.
- `AsRef<T>` and `AsMut<T>` define cheap shared and mutable reference-to-reference conversions.
- `Into<T>` and `From<T>` define infallible consuming value conversions; `From` is the preferred implementation point.
- `TryInto<T>` and `TryFrom<T>` define fallible consuming value conversions with associated `Error`.
- `FloatToInt` is reexported from `convert/num.rs` behind `convert_float_to_int`.
- Blanket impls lift `AsRef` over `&T` and `&mut T`, lift `AsMut` over `&mut T`, derive `Into<U> for T` from `From<T> for U`, derive reflexive `From<T> for T`, derive `TryInto<U> for T` from `TryFrom<T> for U`, and derive infallible `TryFrom<U> for T` from `Into<T> for U`.
- `Infallible` is an empty enum used as the error type for conversions that cannot fail.

## Control Flow

Conversion dispatch is intentionally thin. `Into::into` calls `U::from(self)`, `From<T> for T` returns the input unchanged, `TryInto::try_into` calls `U::try_from(self)`, and the blanket `TryFrom<U> for T where U: Into<T>` wraps the infallible conversion in `Ok`. `AsRef` and `AsMut` blanket impls recursively call the underlying referent's conversion method.

Concrete impls make `[T]` convert to itself as shared/mutable slices and `str` convert to itself as shared/mutable strings. `From<!> for T` is a reservation impl for future never-type compatibility. `Infallible` methods all match on an impossible value, so formatting, clone, comparison, conversion, and hashing are unreachable at runtime.

## Dependencies

The module imports `crate::error::Error`, `crate::fmt`, `crate::hash::{Hash, Hasher}`, and `crate::marker::PointeeSized`. It includes the sibling `num` module for numeric conversions. Compiler-facing attributes include `#[lang = "From"]`, diagnostic items, const-convert feature gates, reservation impls, and search documentation attributes.

## Integration Points

These traits back the standard conversion ecosystem, the `?` operator's error conversion through `From`, generic bounds such as `AsRef<str>` and `Into<T>`, and numeric conversion impls generated in `convert/num.rs`. `Infallible` integrates with `TryFrom` blanket impls, `Error`, formatting, hashing, and comparison traits.

## Risks

Blanket impl coherence is delicate. Adding reflexive `AsRef` or broader deref-based impls would overlap with existing reference lifting, as noted by the comments. The blanket `TryFrom<U> for T where U: Into<T>` can conflict with more specific future impls. `From<!> for T` is only reserved because stabilizing it directly would affect coherence. `Infallible` may eventually alias `!`, which can make currently distinct function-pointer impls overlap. Conversion trait docs stress that `From`/`Into` must not represent fallible, lossy, or surprising conversions.

## Test/Build Signals

Build signals include trait coherence across blanket impls, const-convert feature compilation, numeric submodule import, and rustdoc for conversion examples. Behavioral tests should cover blanket `From` to `Into`, blanket `TryFrom` to `TryInto`, reflexive conversions, `AsRef`/`AsMut` through references, slice and str concrete impls, `Infallible` trait impls, and `?`-based error conversion behavior in downstream code.
