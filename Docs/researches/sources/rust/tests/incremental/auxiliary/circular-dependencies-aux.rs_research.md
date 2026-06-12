# Research: sources/rust/tests/incremental/auxiliary/circular-dependencies-aux.rs

## Purpose
This file is a focused Rust compiler test fixture for auxiliary crate/module used by an incremental compilation scenario for `circular-dependencies-aux`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `consume_foo`, `produce_foo`.

## Control Flow
The harness compiles the crate across one or more revision(s). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use circular_dependencies::Foo`; harness flags `compile-flags: --crate-type lib --extern circular_dependencies={{build-base}}/circular-dependencies/libcircular_dependencies.rmeta --emit dep-info,metadata`.

## Integration Points
incremental test harness revisions and query dependency graph checks; cross-crate auxiliary build linkage.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `edition: 2021`, `compile-flags: --crate-type lib --extern circular_dependencies={{build-base}}/circular-dependencies/libcircular_dependencies.rmeta --emit dep-info,metadata`.
Expected validation signals include `compile-flags: --crate-type lib --extern circular_dependencies={{build-base}}/circular-dependencies/libcircular_dependencies.rmeta --emit dep-info,metadata`.
