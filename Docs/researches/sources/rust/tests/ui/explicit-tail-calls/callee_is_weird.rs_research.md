# Research: sources/rust/tests/ui/explicit-tail-calls/callee_is_weird.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/callee_is_weird.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 29 lines and 703 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![feature(explicit_tail_calls, exclusive_wrapper, fn_traits, unboxed_closures)]`, `#![expect(incomplete_features)]`.
- Declared Rust items: `struct J`, `impl FnOnce<()> for J`, `fn f`, `fn g`, `fn h`, `fn i`, `fn call_once`, `fn main`, `type Output`.
- Item-kind counts: `fn`=6, `impl`=1, `struct`=1, `type`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- Inline diagnostics expected by compiletest: `become std::sync::SyncView::new(f)() //~ error: tail calls can only be performed with function definitions or pointers`; `become (&mut &std::sync::SyncView::new(f))() //~ error: tail calls can only be performed with function definitions or pointers`; `become J(); //~ error: tail calls can only be performed with function definitions or pointers`.

## Dependencies
- Unstable features enabled or expected: `explicit_tail_calls`, `exclusive_wrapper`, `fn_traits`, `unboxed_closures`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `3`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
