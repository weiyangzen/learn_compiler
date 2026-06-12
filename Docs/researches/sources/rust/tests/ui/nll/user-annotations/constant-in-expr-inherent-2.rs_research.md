# Research: sources/rust/tests/ui/nll/user-annotations/constant-in-expr-inherent-2.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Test that we still check constants are well-formed, even when we there's no type annotation to check.

## Important APIs/Data Structures
1 `trait` item(s): `Z`; 2 `struct` item(s): `A`, `B`; 3 `impl` block(s); 4 `const` item(s): `FUN`, `ASSOCIATED_FUN`, `ALSO_ASSOCIATED_FUN`, `TRAIT_ASSOCIATED_FUN`; 1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 4 error. Representative markers: L23: `//~ ERROR `x` does not live long enough`; L24: `//~ ERROR `x` does not live long enough`; L25: `//~ ERROR `x` does not live long enough`; L26: `//~ ERROR `x` does not live long enough`.
