# Research: sources/rust/compiler/rustc_span/src/analyze_source_file/tests.rs

## Purpose
This file contains unit tests for `analyze_source_file`, verifying line-start detection and multi-byte UTF-8 character recording across short, long, boundary, and mixed cases.

## Important APIs/Data Structures
The `test!` macro defines individual `#[test]` functions from a test name, input text, expected line positions, and expected `(pos, bytes)` multi-byte character pairs. Expected lines are converted to `RelativeBytePos`, and expected multi-byte entries are converted to `MultiByteChar`.

## Control Flow
Each generated test calls `analyze_source_file($text)`, converts expected data into the same types, then asserts equality for line starts and multi-byte character records.

## Dependencies
The tests import `super::*`, so they use the implementation under test plus `RelativeBytePos` and `MultiByteChar` from the surrounding module/crate.

## Integration Points
These tests validate the contract consumed by `SourceFile` line/column and multi-byte mapping logic. They are especially important because the implementation may dispatch to SIMD fast paths depending on target hardware.

## Risks
The tests cover representative boundaries but not every Unicode width or every architecture-specific intrinsic path. Control characters and tabs are intentionally not recorded as `MultiByteChar`; changing analysis to track non-narrow characters would require test updates.

## Test/Build Signals
Running the crate tests should execute cases for empty text, newline positions, same-chunk newline/multibyte combinations, control characters, short/long multibyte input, chunk-boundary multibyte input, tail-boundary multibyte input, tabs/control bytes, and combined output offsets.
