# Research: sources/rust/tests/ui/linkage-attr/unreferenced-used-static-issue-127052.rs

## Purpose
Regression test for keeping a `#[used]` static with link-related attributes even when ordinary reachability would mark it unreferenced. This source is a linkage attribute validation test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include static FOO, fn main.
- Retention behavior is exercised through `#[used]` on static data.

## Control Flow
- Compiletest first applies directives such as build-pass: needs linking.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- No project-local dependencies are visible in this file; it relies on the Rust compiler test harness and standard compiler prelude behavior.

## Integration Points
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Main risk is accidental broadening of the test so it begins covering unrelated compiler behavior.

## Test/Build Signals
- Compiletest directives: build-pass: needs linking.
- Passing signal is successful compiletest execution under the selected mode and target filters.
