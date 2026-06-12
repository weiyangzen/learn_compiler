# Research: sources/rust/src/tools/rustfmt/tests/source/configs/trailing_comma/never.rs

## Purpose
Configuration-specific rustfmt source fixture for `trailing_comma=Never` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `struct FileInput`. Rustfmt option markers: `trailing_comma: Never`. Fixture metrics: 23 lines, 4 comment/doc lines, 1 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under trailing_comma=Never; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
macro calls: `safe_assert_eq`; depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/trailing_comma/never.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `trailing_comma: Never`.
