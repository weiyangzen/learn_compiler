# Research: sources/rust/compiler/rustc_middle/src/middle/dead_code.rs

## Purpose
This file defines data containers for dead-code liveness analysis snapshots and the summary consumed by dead-code linting.

## Important APIs/Data Structures
`DeadCodeLivenessSnapshot` stores `live_symbols` as a `LocalDefIdSet` and `ignored_derived_traits` as a `LocalDefIdMap<FxIndexSet<DefId>>`. `DeadCodeLivenessSummary` stores two snapshots: `pre_deferred_seeding` and `final_result`.

## Control Flow
There is no executable analysis logic in this file. It only declares the snapshot shapes used by analysis providers and lint consumers.

## Dependencies
The structures depend on rustc def-id sets/maps, `FxIndexSet`, and `StableHash`. `DefId` values in `ignored_derived_traits` represent derived trait implementations that should not make items appear used for certain dead-code diagnostics.

## Integration Points
The dead-code analysis provider fills these structures. `pre_deferred_seeding` supports the `dead_code_pub_in_binary` lint before reachable-public and `#[allow(dead_code)]` seeding are applied. `final_result` supports the regular `dead_code` lint after all liveness seeding.

## Risks
Consumers must choose the correct snapshot for the lint being emitted. Mixing pre-deferred and final results can either suppress real diagnostics or produce noisy warnings. Derived-trait ignore sets must stay synchronized with derive expansion behavior.

## Test/Build Signals
Stable hashing verifies query compatibility. Lint UI tests for public-in-binary dead code, normal dead code, derived traits such as `Debug`/`Clone`, and `#[allow(dead_code)]` behavior validate the data semantics.
