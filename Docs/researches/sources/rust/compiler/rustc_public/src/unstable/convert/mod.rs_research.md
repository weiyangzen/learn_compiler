# Research: sources/rust/compiler/rustc_public/src/unstable/convert/mod.rs

## Purpose

`convert/mod.rs` is the root of rustc-to-stable and stable-to-rustc conversion support. It documents the conversion boundary and provides generic `Stable` impls for common container shapes.

## Important APIs and Data Structures

- Submodules: `internal` for `RustcInternal` reverse conversion and `stable` for rustc internal to `rustc_public` conversion.
- Generic `Stable` impls are provided for `&T`, `Option<T>`, `Result<T, E>`, slices, two-tuples, and `RangeInclusive<T>`.
- All conversions take mutable `Tables<BridgeTys>` and a `CompilerCtxt<BridgeTys>`.

## Control Flow

The container impls delegate conversion recursively to contained values. Slices collect converted elements into `Vec`, options and results preserve shape, references defer to the pointee, tuples convert both fields, and inclusive ranges rebuild from converted bounds.

## Dependencies

The module depends on `std::ops::RangeInclusive`, `rustc_public_bridge::Tables`, `CompilerCtxt`, the `Stable` trait, and `BridgeTys`.

## Integration Points

These blanket conversions reduce boilerplate in the stable conversion files for MIR, type, and ABI structures. Any specific conversion impl can rely on these helpers for fields that are optional, borrowed, result-shaped, slice-shaped, or range-shaped.

## Risks

The generic impls preserve container shape but do not add validation. Conversion order can matter when tables intern nested values, so callers should treat `Tables` as a shared mutable conversion state.

## Test and Build Signals

Build signals come from all conversion modules using these blanket impls. Focused tests should cover nested options, results, slices, tuple fields, and range bounds with table-backed inner values.
