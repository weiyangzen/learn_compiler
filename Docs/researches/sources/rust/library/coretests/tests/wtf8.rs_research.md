# Research: sources/rust/library/coretests/tests/wtf8.rs

## Purpose

`wtf8.rs` is a placeholder test file for coretests. It records that all WTF-8 tests live in `library/alloctests/tests/wtf8.rs`.

## Important APIs and Data Structures

This file defines no APIs, data structures, modules, or tests. Its only content is a source comment pointing readers to the allocation-backed WTF-8 test suite.

## Control Flow

There is no control flow. The file compiles as an empty Rust test module if included by the coretests harness.

## Dependencies

There are no imports or direct dependencies. The referenced external test location depends on the allocation test crate, but this file itself does not.

## Integration Points

The file serves as a discoverability marker in `coretests/tests`, preventing readers from assuming WTF-8 coverage is absent while keeping the actual tests in `alloctests`, where allocation-backed WTF-8 types can be exercised.

## Risks

Because it contains no executable tests, it cannot catch regressions by itself. If the referenced alloctests file moves or is removed, this comment can become stale and mislead maintainers.

## Test and Build Signals

The only signal is successful compilation of an effectively empty test file. Real WTF-8 behavioral signals come from `library/alloctests/tests/wtf8.rs` and related `alloc::wtf8` tests.
