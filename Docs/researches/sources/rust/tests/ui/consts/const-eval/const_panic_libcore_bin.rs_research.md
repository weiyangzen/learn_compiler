# Research: sources/rust/tests/ui/consts/const-eval/const_panic_libcore_bin.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const panic libcore bin`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `lang_items`.

## Important APIs/Data Structures
- `const Z` is declared in `const Z: () = panic!("cheese");`.
- `const Y` is declared in `const Y: () = unreachable!();`.
- `const X` is declared in `const X: () = unimplemented!();`.
- `fn eh` is declared in `fn eh() {}`.
- `static EH_CATCH_TYPEINFO` is declared in `static EH_CATCH_TYPEINFO: u8 = 0;`.
- `fn panic` is declared in `fn panic(_info: &PanicInfo) -> ! {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 3 named const item(s).
- defines 1 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- panic paths exercise const-eval or diagnostic behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use core::panic::PanicInfo;`
- uses macro invocation `panic!`.
- uses macro invocation `unimplemented!`.
- uses macro invocation `unreachable!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![crate_type = "bin"]`; `#![feature(lang_items)]`; `#![no_main]`; `#![no_std]`; `#[lang = "eh_personality"]`; `#[lang = "eh_catch_typeinfo"]`; `#[panic_handler]`; `//~^ ERROR evaluation panicked`.
- Inline diagnostic annotations are part of the pass/fail signal.
