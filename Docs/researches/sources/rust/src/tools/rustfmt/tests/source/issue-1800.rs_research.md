# Research: sources/rust/src/tools/rustfmt/tests/source/issue-1800.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `fn a`. Conditional forms present: `#[cfg(feature    =    "foo")]`. Fixture metrics: 3 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `a`.

## Dependencies
conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-1800.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
