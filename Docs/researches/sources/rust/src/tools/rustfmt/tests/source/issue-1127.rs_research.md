# Research: sources/rust/src/tools/rustfmt/tests/source/issue-1127.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `fn a_very_very_very_very_very_very_very_very_very_very_very_long_function_name`, `enum TestEnum`, `fn main`. Rustfmt option markers: `max_width: 120`, `match_arm_blocks: false`, `match_block_trailing_comma: true`. Fixture metrics: 23 lines, 3 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `a_very_very_very_very_very_very_very_very_very_very_very_long_function_name`, `main`; match expressions provide branch-formatting coverage.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-1127.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `max_width: 120`, `match_arm_blocks: false`, `match_block_trailing_comma: true`.
