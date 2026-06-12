# Research: sources/rust/tests/ui/consts/const-eval/assign-to-static-within-other-static.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `assign to static within other static`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `static mut` is declared in `static mut FOO: u32 = 42;`.
- `static BOO` is declared in `static BOO: () = unsafe {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::cell::UnsafeCell;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR modifying a static's initial value`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
