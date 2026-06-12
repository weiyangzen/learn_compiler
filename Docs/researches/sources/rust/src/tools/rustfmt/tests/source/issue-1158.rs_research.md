# Research: sources/rust/src/tools/rustfmt/tests/source/issue-1158.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `trait T`. Fixture metrics: 3 lines, 0 comment/doc lines, 1 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
macro calls: `itemmacro`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-1158.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
