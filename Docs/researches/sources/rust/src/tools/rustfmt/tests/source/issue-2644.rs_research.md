# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2644.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `fn foo`. Rustfmt option markers: `max_width: 80`. Fixture metrics: 11 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`; match expressions provide branch-formatting coverage.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-2644.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `max_width: 80`.
