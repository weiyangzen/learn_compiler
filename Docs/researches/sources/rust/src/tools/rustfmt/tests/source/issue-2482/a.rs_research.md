# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2482/a.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `mod c`, `mod a`, `fn a`, `mod b`. Rustfmt option markers: `reorder_modules: true`. Fixture metrics: 9 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `a`.

## Dependencies
module declarations: `c`, `b`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-2482/a.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `reorder_modules: true`.
