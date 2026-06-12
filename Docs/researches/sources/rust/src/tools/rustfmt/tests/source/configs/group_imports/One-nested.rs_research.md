# Research: sources/rust/src/tools/rustfmt/tests/source/configs/group_imports/One-nested.rs

## Purpose
Configuration-specific rustfmt source fixture for `group_imports=One` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `mod test`. Rustfmt option markers: `group_imports: One`. Fixture metrics: 7 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under group_imports=One; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
use imports: `crate::foo::bar`, `std::path`, `crate::foo::bar2`; depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/group_imports/One-nested.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `group_imports: One`.
