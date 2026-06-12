# Research: sources/rust/tests/ui/consts/const-array-oob.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const array oob`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const FOO` is declared in `const FOO: [usize; 3] = [1, 2, 3];`.
- `const BAR` is declared in `const BAR: usize = FOO[5];`.
- `const BLUB` is declared in `const BLUB: [u32; FOO[4]] = [5, 6];`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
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
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR: index out of bounds: the length is 3 but the index is 5`; `//~^ ERROR index out of bounds: the length is 3 but the index is 4`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
