# Research: sources/rust/compiler/rustc_session/src/config/native_libs/tests.rs

## Purpose

This file unit-tests the low-level splitter for `-l` native library option values.

## Important APIs/Data Structures

The test imports `NativeLibParts` and `split_native_lib_value`. It aliases `NativeLibParts` as `P` to keep expected values compact.

## Control Flow

The `split` test defines a table of input strings and expected parts, including empty strings, plain names, renames, kind prefixes, modifier prefixes, combined kind/modifier/name/rename forms, and unusual delimiter-heavy strings. It loops through the examples, prints the input for debugging, calls the splitter, and asserts equality.

## Dependencies

The test depends only on the parent `native_libs` module's internal splitter and parts struct.

## Integration Points

The splitter output is consumed by `parse_native_lib`, so these tests guard the first phase of `-l` parsing before validation of kinds, modifiers, and empty names.

## Risks

The test intentionally covers implementation details and even comments that deletion may be reasonable if it gets in the way. It does not test semantic validation, unstable gating, duplicate modifiers, or final `NativeLib` construction.

## Test/Build Signals

One `#[test]` function is defined. It will fail if delimiter precedence or the `NativeLibParts` shape changes.
