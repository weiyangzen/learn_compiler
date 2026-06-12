# Research: sources/rust/tests/ui/consts/auxiliary/issue-17718-aux.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `issue 17718 aux`. It is scoped to `sources/rust/tests/ui/consts/auxiliary` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is governed by compiletest defaults and any adjacent stderr baselines.

## Important APIs/Data Structures
- `const C1` is declared in `pub const C1: usize = 1;`.
- `const C2` is declared in `pub const C2: atomic::AtomicUsize = atomic::AtomicUsize::new(0);`.
- `const C3` is declared in `pub const C3: fn() = { fn foo() {} foo };`.
- `const C4` is declared in `pub const C4: usize = C1 * C1 + C1 / C1;`.
- `const C5` is declared in `pub const C5: &'static usize = &C4;`.
- `static S1` is declared in `pub static S1: usize = 3;`.
- `static S2` is declared in `pub static S2: atomic::AtomicUsize = atomic::AtomicUsize::new(0);`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 5 named const item(s).
- defines 2 static item(s).

## Dependencies
- `use std::sync::atomic;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- This file is an auxiliary crate consumed by a sibling UI test rather than a standalone user-facing test.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- No explicit compiletest header directives were found in the source; default UI-test handling applies.
