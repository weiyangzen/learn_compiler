# Research: sources/rust/tests/debuginfo/unreachable-locals.rs

## Purpose
This file is a focused Rust compiler test fixture for source location, lexical scope, and variable visibility coverage for `unreachable-locals`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: No need to actually run the debugger, just make sure that the compiler can | handle locals in unreachable code. | nested block.

## Important APIs/Data Structures
functions: `after_return`, `after_panic`, `after_diverging_function`, `after_break`, `after_continue`, `main`, `diverge`, `some_predicate`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint. Harness directives run 0 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness.

## Risks
line tables, variable scopes, and optimizer decisions can make debugger expectations fragile.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`.
Expected validation signals include `compile-flags:-g`.
