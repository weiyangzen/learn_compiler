# Research: sources/rust/library/std/src/num/mod.rs

## Purpose

This file is the top-level `std::num` module. It exposes numeric helper types and parse/conversion error types by re-exporting definitions from `core::num`.

## Important APIs and Data Structures

- Re-exported error/category types: `IntErrorKind`, `FpCategory`, `ParseFloatError`, `ParseIntError`, and `TryFromIntError`.
- Re-exported wrappers and marker-like types: `NonZero`, `Saturating`, `Wrapping`, and unstable `ZeroablePrimitive`.
- Re-exported signed nonzero integer aliases: `NonZeroI8`, `NonZeroI16`, `NonZeroI32`, `NonZeroI64`, `NonZeroI128`, and `NonZeroIsize`.
- Re-exported unsigned nonzero integer aliases: `NonZeroU8`, `NonZeroU16`, `NonZeroU32`, `NonZeroU64`, `NonZeroU128`, and `NonZeroUsize`.

## Control Flow

There is no runtime control flow. The module is a curated list of public re-exports, each annotated with the appropriate stability metadata. Name resolution maps `std::num::*` users to `core::num::*` definitions.

## Dependencies

The only implementation dependency is `core::num`. The module-level documentation describes the purpose of numeric support types. Stability attributes encode the release history and feature gates for each re-export.

## Integration Points

`std::num` is a public compatibility namespace for numeric types that are fundamentally defined in `core`. It integrates no-std-compatible definitions into the standard library facade. Downstream code importing from `std::num` relies on these re-exports to remain stable even as the canonical implementation lives in `core`.

## Risks

- Removing or renaming a re-export is a breaking public API change.
- Incorrect stability attributes can expose unstable APIs too broadly or hide stable APIs.
- Re-export grouping must preserve documentation visibility and rustdoc links.
- `ZeroablePrimitive` is unstable and must remain correctly feature-gated.

## Test and Build Signals

Compile tests and rustdoc output are the main signals. Successful builds verify that every re-exported `core::num` item exists and has compatible visibility. API stability tests should catch accidental changes to the public `std::num` namespace.
