# Research: sources/rust/tests/ui/consts/const-cast-different-types.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const cast different types`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const a` is declared in `const a: &str = "foo";`.
- `const b` is declared in `const b: *const u8 = a as *const u8; //~ ERROR casting`.
- `const c` is declared in `const c: *const u8 = &a as *const u8; //~ ERROR casting`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `const b: *const u8 = a as *const u8; //~ ERROR casting`; `const c: *const u8 = &a as *const u8; //~ ERROR casting`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
