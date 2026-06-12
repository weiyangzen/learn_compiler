# Research: sources/rust/tests/ui/consts/const-err-early.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const err early`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const A` is declared in `pub const A: i8 = -i8::MIN; //~ ERROR overflow`.
- `const B` is declared in `pub const B: u8 = 200u8 + 200u8; //~ ERROR overflow`.
- `const C` is declared in `pub const C: u8 = 200u8 * 4; //~ ERROR overflow`.
- `const D` is declared in `pub const D: u8 = 42u8 - (42u8 + 1); //~ ERROR overflow`.
- `const E` is declared in `pub const E: u8 = [5u8][1]; //~ ERROR index out of bounds`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 5 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `pub const A: i8 = -i8::MIN; //~ ERROR overflow`; `pub const B: u8 = 200u8 + 200u8; //~ ERROR overflow`; `pub const C: u8 = 200u8 * 4; //~ ERROR overflow`; `pub const D: u8 = 42u8 - (42u8 + 1); //~ ERROR overflow`; `pub const E: u8 = [5u8][1]; //~ ERROR index out of bounds`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
