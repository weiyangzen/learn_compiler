# Research: sources/rust/tests/ui/consts/const-eval/ub-upvars.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub upvars`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const BAD_UPVAR` is declared in `const BAD_UPVAR: &dyn FnOnce() = &{ //~ ERROR null reference`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::mem;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ edition:2015..2021`; `//@ stderr-per-bitwidth`; `#![allow(invalid_value)]`; `//@ ignore-parallel-frontend different alloc ids`; `const BAD_UPVAR: &dyn FnOnce() = &{ //~ ERROR null reference`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
