# Research: sources/rust/src/tools/rustfmt/tests/writemode/source/modified.rs

## Purpose

This small rustfmt writemode fixture tests `write_mode: modified`, where rustfmt reports only modified lines or regions instead of full formatted output.

## Important APIs and Data Structures

The file-level directive `rustfmt-write_mode: modified` is the key configuration API. The syntax examples are deliberately split function declarations and a malformed-looking `cfg` attribute to produce clear modified-region output.

## Control Flow

Rustfmt parses the file, formats the broken-up function and attribute layout, and the writemode harness checks the modified-output behavior. There is no intended runtime control flow.

## Dependencies

Dependencies are rustfmt's old write-mode compatibility path, parser recovery over oddly spaced Rust syntax, and diff generation for modified output.

## Integration Points

It integrates with rustfmt writemode regression tests that preserve legacy output modes. It helps ensure modified-region reporting remains stable for multi-line item headers and attributes.

## Risks

Risks include making the source too normal, which reduces modified-output coverage, or replacing the deprecated-looking directive without understanding test expectations. The source is intentionally minimal and whitespace-sensitive.

## Test and Build Signals

The signal is rustfmt writemode comparison for modified output. Compilation is not a relevant check.
