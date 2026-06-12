# Research: sources/rust/tests/ui/issues/issue-74236/auxiliary/dep.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 74236, stored in the issue regression area. It exercises `dep` under edition:2018 and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Reexport built-in attribute without a DefId (requires Rust 2018). This export needs to be after the built-in attribute to trigger the bug..

## Important APIs/Data Structures
- struct `Pub`

## Control Flow
The file is primarily declarative or diagnostic-oriented; the compiler front end processes attributes, items, and expected-error annotations without relying on a rich runtime path. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- `mod private { pub struct Pub; }`
- `edition:2018`

## Integration Points
- Rust UI harness directives: `edition:2018`.
- This is an auxiliary crate/source used by a sibling UI test; integration is through `aux-build` or explicit extern crate use in the paired main test.

## Risks
- Edition-specific resolution or method lookup changes can alter the expected behavior.
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `edition:2018`.
- Source size: 8 lines, 255 bytes; report generated from this file only.
