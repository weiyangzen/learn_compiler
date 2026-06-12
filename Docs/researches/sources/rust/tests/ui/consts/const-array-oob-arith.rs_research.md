# Research: sources/rust/tests/ui/consts/const-array-oob-arith.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const array oob arith`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const ARR` is declared in `const ARR: [i32; 6] = [42, 43, 44, 45, 46, 47];`.
- `const IDX` is declared in `const IDX: usize = 3;`.
- `const VAL` is declared in `const VAL: i32 = ARR[IDX];`.
- `const BONG` is declared in `const BONG: [i32; (ARR[0] - 41) as usize] = [5];`.
- `const BLUB` is declared in `const BLUB: [i32; (ARR[0] - 40) as usize] = [5];`.
- `const BOO` is declared in `const BOO: [i32; (ARR[0] - 41) as usize] = [5, 99];`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 6 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR: mismatched types`; `//~| NOTE: expected an array`; `//~| NOTE: expected because`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
