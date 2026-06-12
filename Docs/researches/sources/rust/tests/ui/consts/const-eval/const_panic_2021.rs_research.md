# Research: sources/rust/tests/ui/consts/const-eval/const_panic_2021.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const panic 2021`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const MSG` is declared in `const MSG: &str = "hello";`.
- `const A` is declared in `const A: () = std::panic!("blåhaj");`.
- `const B` is declared in `const B: () = std::panic!();`.
- `const C` is declared in `const C: () = std::unreachable!();`.
- `const D` is declared in `const D: () = std::unimplemented!();`.
- `const E` is declared in `const E: () = std::panic!("{}", MSG);`.
- `const A_CORE` is declared in `const A_CORE: () = core::panic!("shark");`.
- `const B_CORE` is declared in `const B_CORE: () = core::panic!();`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 11 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- panic paths exercise const-eval or diagnostic behavior.

## Dependencies
- uses macro invocation `panic!`.
- uses macro invocation `unimplemented!`.
- uses macro invocation `unreachable!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ edition:2021`; `#![crate_type = "lib"]`; `//~^ ERROR evaluation panicked`.
- Inline diagnostic annotations are part of the pass/fail signal.
