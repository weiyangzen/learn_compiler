# Research: sources/rust/tests/incremental/circular-dependencies.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `circular-dependencies`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: ignore-tidy-linelength | [bfail2]~^ NOTE there are multiple different versions of crate `circular_dependencies` in the dependency graph | [bfail2]~| NOTE there are multiple different versions of crate `circular_dependencies` in the dependency graph | [bfail2]~| NOTE this is the expected type.

## Important APIs/Data Structures
structs: `Foo`; functions: `consume_foo`, `produce_foo`, `test`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`bpass1`, `bfail2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bfail2`, `edition: 2021`, `[bpass1] compile-flags: --crate-type lib --emit dep-info,metadata`, `[bfail2] aux-build: circular-dependencies-aux.rs`, `[bfail2] compile-flags: --test --extern aux={{build-base}}/circular-dependencies/auxiliary/libcircular_dependencies_aux.rmeta -L dependency={{build-base}}/circular-dependencies`.
Expected validation signals include `revisions: bpass1 bfail2`.
