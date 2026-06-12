# Research: sources/rust/tests/ui/consts/const-eval/parse_ints.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `parse ints`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const _OK` is declared in `const _OK: () = match i32::from_str_radix("-1234", 10) {`.
- `const _TOO_LOW` is declared in `const _TOO_LOW: () = { u64::from_str_radix("12345ABCD", 1); }; //~ ERROR radix must lie in the range `[2, 36]``.
- `const _TOO_HIGH` is declared in `const _TOO_HIGH: () = { u64::from_str_radix("12345ABCD", 37); }; //~ ERROR radix must lie in the range `[2, 36]``.
- `fn main` is declared in `fn main () {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- panic paths exercise const-eval or diagnostic behavior.
- match expressions test pattern, discriminant, or value selection behavior.

## Dependencies
- uses macro invocation `assert!`.
- uses macro invocation `panic!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ ignore-backends: gcc`; `const _TOO_LOW: () = { u64::from_str_radix("12345ABCD", 1); }; //~ ERROR radix must lie in the range `[2, 36]``; `const _TOO_HIGH: () = { u64::from_str_radix("12345ABCD", 37); }; //~ ERROR radix must lie in the range `[2, 36]``.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
