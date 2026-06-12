# Research: sources/rust/src/tools/rustfmt/tests/source/issue-1239.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `fn foo`. Fixture metrics: 9 lines, 0 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-1239.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
