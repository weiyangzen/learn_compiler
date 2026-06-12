# Research: sources/rust/src/tools/rustfmt/tests/source/configs/brace_style/item_always_next_line.rs

## Purpose
Configuration-specific rustfmt source fixture for `brace_style=AlwaysNextLine` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `enum Foo`, `struct Bar`, `struct Lorem`, `struct Dolor`, `mod tests`, `fn it_works`. Rustfmt option markers: `brace_style: AlwaysNextLine`. Conditional forms present: `#[cfg(test)]`. Fixture metrics: 20 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under brace_style=AlwaysNextLine; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
conditional compilation attributes are part of the dependency surface; depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/brace_style/item_always_next_line.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `brace_style: AlwaysNextLine`. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration. Contains in-file test functions: `it_works`.
