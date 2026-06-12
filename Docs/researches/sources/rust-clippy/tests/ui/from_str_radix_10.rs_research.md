# Research: sources/rust-clippy/tests/ui/from_str_radix_10.rs

## Purpose
This UI test exercises `clippy::from_str_radix_10`, `clippy::needless_borrow` coverage for from str radix 10 scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::from_str_radix_10, clippy::needless_borrow
- Functions: from_str_radix, add, main, issue_12731, foo, fix_str_ref_check
- Structs: Test
- Impl blocks: std::ops::Add<Test> for Test
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include from_str_radix, main, issue_12731, foo, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::from_str_radix_10)]; #![allow(clippy::needless_borrow)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::from_str_radix_10, clippy::needless_borrow, allowing the harness to run the focused scenario without external setup.
- Module declarations such as some_mod define local integration boundaries for item ordering and name resolution.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 86 lines, 2186 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::from_str_radix_10)]; #![allow(clippy::needless_borrow)].
- Inline comments mark expected behavior, including: fake function that shouldn't trigger the lint; all of these should trigger the lint; none of these should trigger the lint; https://github.com/rust-lang/rust-clippy/issues/12731.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
