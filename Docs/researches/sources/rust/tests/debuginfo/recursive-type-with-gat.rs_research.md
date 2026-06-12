# Research: sources/rust/tests/debuginfo/recursive-type-with-gat.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `recursive-type-with-gat`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
traits: `Functor`; type aliass: `With`, `With`, `With`, `With`; structs: `IdFunctor`, `Compose`; enums: `Value`; functions: `main`.
Key attributes include `#![allow(sized_hierarchy_migration)]`, `#![feature(sized_hierarchy)] // added to keep parameters unconstrained`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint. Harness directives run 0 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags: -Cdebuginfo=2`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness.

## Risks
line tables, variable scopes, and optimizer decisions can make debugger expectations fragile.

## Test/Build Signals
Harness directives/signals: `compile-flags: -Cdebuginfo=2`.
Expected validation signals include `compile-flags: -Cdebuginfo=2`.
