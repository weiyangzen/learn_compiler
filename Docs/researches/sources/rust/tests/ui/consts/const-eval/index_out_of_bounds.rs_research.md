# Research: sources/rust/tests/ui/consts/const-eval/index_out_of_bounds.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `index out of bounds`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `static FOO` is declared in `static FOO: i32 = [][0];`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR E0080`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
