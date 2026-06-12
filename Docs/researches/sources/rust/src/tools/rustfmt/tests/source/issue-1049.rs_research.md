# Research: sources/rust/src/tools/rustfmt/tests/source/issue-1049.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `fn reborrow_mut`, `fn merge`, `impl Handle`, `type that`, `fn veeeeeeeeeeeeeeeeeeeeery_long_name`, `fn veeeeeeeeeeeeeeeeeeeeeery_long_name`, `fn veeeeeeeeeeeeeeeeeeeeeeery_long_name`. Fixture metrics: 18 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `reborrow_mut`, `merge`, `veeeeeeeeeeeeeeeeeeeeery_long_name`, `veeeeeeeeeeeeeeeeeeeeeery_long_name`, `veeeeeeeeeeeeeeeeeeeeeeery_long_name`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-1049.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
