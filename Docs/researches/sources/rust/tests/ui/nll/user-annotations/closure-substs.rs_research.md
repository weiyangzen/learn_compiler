# Research: sources/rust/tests/ui/nll/user-annotations/closure-substs.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Test that we enforce user-provided type annotations on closures.

## Important APIs/Data Structures
5 `fn` item(s): `foo`, `foo1`, `bar`, `bar1`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises early `return` paths, closures, method or function calls, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 4 error. Representative markers: L6: `//~ ERROR lifetime may not live long enough`; L13: `//~ ERROR lifetime may not live long enough`; L20: `//~ ERROR lifetime may not live long enough`; L27: `//~ ERROR borrowed data escapes outside of closure`.
