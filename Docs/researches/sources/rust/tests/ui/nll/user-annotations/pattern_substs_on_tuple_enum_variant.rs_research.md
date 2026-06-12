# Research: sources/rust/tests/ui/nll/user-annotations/pattern_substs_on_tuple_enum_variant.rs

## Purpose
NLL user-annotation and MIR type-checking UI test focused on `pattern_substs_on_tuple_enum_variant`. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `enum` item(s): `Foo`; 3 `fn` item(s): `in_let`, `in_match`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L8: `//~^ ERROR `y` does not live long enough`; L15: `//~^ ERROR `y` does not live long enough`.
