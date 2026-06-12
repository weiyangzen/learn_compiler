# Research: sources/rust/tests/ui/nll/polonius/location-insensitive-scopes-issue-117146.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This is a non-regression test for issue #117146, where NLL and `-Zpolonius=next` computed different loan scopes when a region flowed into an SCC whose representative was an existential region. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
2 `fn` item(s): `main`, `bad`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ revisions: nll polonius`; `@ [polonius] compile-flags: -Zpolonius=next`. Inline compiletest diagnostics include 6 error. Representative markers: L11: `//[nll]~^ ERROR `a` does not live long enough`; L12: `//[polonius]~^^ ERROR `a` does not live long enough`; L14: `//[nll]~^ ERROR implementation of `Fn``; L15: `//[nll]~| ERROR implementation of `FnOnce``. Additional markers continue through the file.
