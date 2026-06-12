# Research: sources/rust/tests/ui/nll/issue-69114-static-mut-ty.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Check that borrowck ensures that `static mut` items have the expected type. FIXME(static_mut_refs): Do not allow `static_mut_refs` lint

## Important APIs/Data Structures
3 `static` item(s): `FOO`, `BAR`, `BAR_ELIDED`; 3 `fn` item(s): `main`, `set_bar`, `set_bar_elided`. lint attributes: `allow(static_mut_refs)`. Key language surfaces: lifetimes.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, unsafe blocks or functions, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L23: `//~^ ERROR does not live long enough`; L31: `//~^ ERROR does not live long enough`.
