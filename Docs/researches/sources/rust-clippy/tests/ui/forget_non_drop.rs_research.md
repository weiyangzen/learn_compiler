# Research: sources/rust-clippy/tests/ui/forget_non_drop.rs

## Purpose
This UI test exercises `clippy::forget_non_drop` coverage for forget non drop scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::forget_non_drop
- Functions: forget_generic, main, drop
- Structs: Foo, Bar, Baz
- Impl blocks: Drop for Bar
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::forget_non_drop)]
- Imports: core::mem::forget

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::forget_non_drop, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 30 lines, 442 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::forget_non_drop)].
- Inline comments mark expected behavior, including: Don't lint; Lint.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
