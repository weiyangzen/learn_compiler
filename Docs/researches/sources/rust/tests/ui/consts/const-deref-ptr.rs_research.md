# Research: sources/rust/tests/ui/consts/const-deref-ptr.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const deref ptr`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `static C` is declared in `static C: u64 = unsafe { *(0xdeadbeef as *const u64) };`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR dangling pointer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
