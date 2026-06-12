# Research: sources/rust/compiler/rustc_data_structures/src/stack.rs

## Purpose
This module provides a single helper for growing the stack around deep recursive compiler operations.

## Important APIs/Data Structures
`ensure_sufficient_stack` wraps a closure in `stacker::maybe_grow`. Constants define a 100 KB red zone and a per-recursion stack allocation of 1 MB, or 16 MB on AIX.

## Control Flow
Callers place `ensure_sufficient_stack(|| ...)` at recursion boundaries. `stacker` decides whether to run on the current stack or grow before invoking the closure.

## Dependencies
The module depends on the external `stacker` crate and target OS configuration.

## Integration Points
AST/HIR/MIR visitors and other recursive compiler algorithms can call this to prevent stack overflow without changing their recursion model.

## Risks
Overuse adds overhead; underuse leaves deeply nested inputs vulnerable to stack overflow. The constants must cover worst-case non-instrumented stack usage below each guarded point.

## Test/Build Signals
There are no local tests; behavior is usually validated by compiler stress tests with deeply nested programs.
