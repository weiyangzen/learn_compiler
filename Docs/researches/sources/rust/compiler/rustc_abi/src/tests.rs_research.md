# Research: sources/rust/compiler/rustc_abi/src/tests.rs

## Purpose

This file provides unit tests for selected public primitives from `rustc_abi/src/lib.rs`. Its coverage is focused and low-level: it validates canonical alignment constants and exercises the wraparound range-containment semantics used for scalar valid ranges and niche calculations.

## Important APIs and Data Structures

- `Align::ONE`, `Align::EIGHT`, and `Align::from_bytes` are checked for expected constant construction.
- `Size::from_bytes` supplies integer widths for wrapping semantics, primarily one-byte and sixteen-byte sizes.
- `WrappingRange { start, end }` is the core test subject. The tests cover non-wrapping ranges, wrapping ranges, full ranges, canonical and non-canonical full coverage, unsigned-like and signed-like byte ranges, boolean ranges, and compact wrapping ranges.
- `WrappingRange::contains_range` is the important API under test.

## Control Flow

`align_constants` performs two direct equality assertions. `wrapping_range_contains_range` constructs a sequence of `WrappingRange` values and asserts positive and negative containment relationships under specific `Size` widths. It first tests a non-wrapping range, then a wrapping range, then full or effectively full ranges, then compares byte-sized `u8` and `i8` style ranges under one-byte and sixteen-byte interpretations.

## Dependencies

The file imports all crate-root items through `use super::*`, so it depends on the definitions in the sibling `lib.rs`. It uses Rust's built-in test harness and no external crates beyond what the crate already needs to compile.

## Integration Points

These tests guard behavior that higher-level layout code relies on when deciding whether one valid-value range is contained in another. This matters for scalar validity, enum niche encoding, and conversions between source language validity constraints and backend range metadata. The byte-width-dependent cases document that the same numeric range can have different containment behavior depending on the target scalar size.

## Risks

The test file is narrow. It does not cover `TargetDataLayout` parsing, `Size` checked arithmetic, `Align` error cases, `Niche::reserve`, `BackendRepr`, field shapes, or variant layouts. The `WrappingRange` assertions are valuable because the implementation uses subtle truncating and wrapping arithmetic; regressions outside the exact cases listed here may still pass.

## Test and Build Signals

The tests are compiled only when the crate root's `#[cfg(test)] mod tests` is active. They should run as ordinary Rust unit tests for `rustc_abi`. A passing run confirms basic alignment constants and an important matrix of `WrappingRange::contains_range` behavior, but it is not a complete ABI layout validation suite.
