# Research: sources/rust/tests/ui/nll/user-annotations/dump-adt-brace-struct.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Unit test for the "user substitutions" that are annotated on each node.

## Important APIs/Data Structures
1 `struct` item(s): `SomeStruct`; 1 `fn` item(s): `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 1 error. Representative markers: L21: `//~ ERROR [&'static u32]`.
