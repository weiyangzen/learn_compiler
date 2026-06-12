# Research: sources/rust/src/tools/rustfmt/tests/source/configs/format_generated_files/false_with_generated_marker_line_search_limit.rs

## Purpose
Configuration-specific rustfmt source fixture for `format_generated_files=false, generated_marker_line_search_limit=15` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `fn main`. Rustfmt option markers: `format_generated_files: false`, `generated_marker_line_search_limit: 15`. Fixture metrics: 10 lines, 3 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under format_generated_files=false, generated_marker_line_search_limit=15; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/format_generated_files/false_with_generated_marker_line_search_limit.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `format_generated_files: false`, `generated_marker_line_search_limit: 15`.
