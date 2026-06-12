# Research: sources/rust/tests/ui/nll/user-annotations/dump-fn-method.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Unit test for the "user substitutions" that are annotated on each node. Note: we reference the names T and U in the comments below.

## Important APIs/Data Structures
1 `trait` item(s): `Bazoom`; 1 `impl` block(s); 3 `fn` item(s): `method`, `foo`, `main`. feature gates: `rustc_attrs`. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 4 error. Representative markers: L28: `//~ ERROR [&'static u32]`; L34: `//~ ERROR [^c_0, u32, ^c_1]`; L43: `//~ ERROR [u8, &'static u16, u32]`; L51: `//~ ERROR [^c_0, ^c_1, u32]`.
