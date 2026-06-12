# Research: sources/rust/src/tools/rustfmt/tests/source/configs/match_arm_indent/attrs.rs

## Purpose
Configuration-specific rustfmt source fixture for `match_arm_indent=false` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `fn single_oneline`, `fn single_multiline`, `fn multiple`. Rustfmt option markers: `match_arm_indent: false`. Conditional forms present: `#[cfg(sslv2)]`, `#[cfg(TLSv1)]`, `#[cfg(sslv23)]`. Fixture metrics: 24 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under match_arm_indent=false; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
conditional compilation attributes are part of the dependency surface; depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/match_arm_indent/attrs.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `match_arm_indent: false`. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
