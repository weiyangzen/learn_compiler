# Research: sources/rust/tests/ui/nll/user-annotations/type_ascription_static_lifetime.rs

## Purpose
NLL user-annotation and MIR type-checking UI test focused on `type_ascription_static_lifetime`.

## Important APIs/Data Structures
1 `fn` item(s): `main`. feature gates: `type_ascription`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L6: `//~ ERROR E0597`.
