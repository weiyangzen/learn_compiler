# Research: sources/rust/src/tools/rustfmt/tests/source/issue-1124.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `mod a`. Rustfmt option markers: `reorder_imports: true`. Fixture metrics: 15 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `d; use c; use b; use a`, `z`, `y`, `x`, `a`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-1124.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `reorder_imports: true`.
