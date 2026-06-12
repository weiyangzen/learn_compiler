# Research: sources/rust/tests/ui/consts/const-eval/const_panic.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const panic`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const MSG` is declared in `const MSG: &str = "hello";`.
- `const Z` is declared in `const Z: () = std::panic!("cheese");`.
- `const Z2` is declared in `const Z2: () = std::panic!();`.
- `const Y` is declared in `const Y: () = std::unreachable!();`.
- `const X` is declared in `const X: () = std::unimplemented!();`.
- `const W` is declared in `const W: () = std::panic!(MSG);`.
- `const W2` is declared in `const W2: () = std::panic!("{}", MSG);`.
- `const Z_CORE` is declared in `const Z_CORE: () = core::panic!("cheese");`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 13 named const item(s).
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
- Compiletest directives/annotations observed: `//@ edition:2015..2021`; `#![allow(non_fmt_panics)]`; `#![crate_type = "lib"]`; `//~^ ERROR evaluation panicked`.
- Inline diagnostic annotations are part of the pass/fail signal.
