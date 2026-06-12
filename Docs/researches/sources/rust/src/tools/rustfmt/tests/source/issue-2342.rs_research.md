# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2342.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `struct Foo`. Rustfmt option markers: `max_width: 80`. Conditional forms present: `#[cfg(feature = "serde")]`. Fixture metrics: 5 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-2342.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `max_width: 80`. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
