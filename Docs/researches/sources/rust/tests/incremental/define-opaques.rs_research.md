# Research: sources/rust/tests/incremental/define-opaques.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `define-opaques`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: [bfail2]~^ ERROR item does not constrain `Foo::{opaque#0}`.

## Important APIs/Data Structures
type aliass: `Foo`; functions: `a`, `b`, `main`.
Key attributes include `#![feature(type_alias_impl_trait)]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `bfail2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
const-generic/type-system changes can alter dependency hashing.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 bfail2`.
Expected validation signals include `revisions: rpass1 bfail2`.
