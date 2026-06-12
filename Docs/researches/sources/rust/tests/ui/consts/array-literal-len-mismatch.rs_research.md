# Research: sources/rust/tests/ui/consts/array-literal-len-mismatch.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `array literal len mismatch`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const NUMBERS` is declared in `const NUMBERS: [u8; 3] = [10, 20];`.
- `fn main` is declared in `fn main() {}`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR mismatched types`; `//~^^ HELP consider specifying the actual array length`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
