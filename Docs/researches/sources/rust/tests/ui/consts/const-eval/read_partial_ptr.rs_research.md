# Research: sources/rust/tests/ui/consts/const-eval/read_partial_ptr.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `read partial ptr`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const PARTIAL_OVERWRITE` is declared in `const PARTIAL_OVERWRITE: () = {`.
- `const PTR_BYTES_SWAP` is declared in `const PTR_BYTES_SWAP: () = {`.
- `const PTR_BYTES_REPEAT` is declared in `const PTR_BYTES_REPEAT: () = {`.
- `const PTR_BYTES_MIX` is declared in `const PTR_BYTES_MIX: () = {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ ignore-parallel-frontend different alloc ids`; `let x = *p; //~ ERROR: unable to read parts of a pointer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
