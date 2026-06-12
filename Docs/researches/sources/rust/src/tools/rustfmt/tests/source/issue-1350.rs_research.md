# Research: sources/rust/src/tools/rustfmt/tests/source/issue-1350.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `impl Struct`, `fn fun`. Rustfmt option markers: `max_width: 120`, `comment_width: 110`. Fixture metrics: 16 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `fun`; match expressions provide branch-formatting coverage.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-1350.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `max_width: 120`, `comment_width: 110`.
