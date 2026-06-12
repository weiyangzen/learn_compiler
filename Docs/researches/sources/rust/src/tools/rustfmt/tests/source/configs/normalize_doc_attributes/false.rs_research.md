# Research: sources/rust/src/tools/rustfmt/tests/source/configs/normalize_doc_attributes/false.rs

## Purpose
Configuration-specific rustfmt source fixture for `normalize_doc_attributes=false` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `enum Foo`, `enum Bar`, `mod FooBar`. Rustfmt option markers: `normalize_doc_attributes: false`. Fixture metrics: 13 lines, 6 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under normalize_doc_attributes=false; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/normalize_doc_attributes/false.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_doc_attributes: false`.
