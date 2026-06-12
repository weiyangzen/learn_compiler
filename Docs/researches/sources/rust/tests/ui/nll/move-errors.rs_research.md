# Research: sources/rust/tests/ui/nll/move-errors.rs

## Purpose
NLL borrow-checker UI regression test focused on `move-errors`. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
4 `struct` item(s): `A`, `C`, `D`, `F`; 1 `enum` item(s): `B`; 2 `impl` block(s); 16 `fn` item(s): `suggest_remove_deref`, `suggest_borrow`, `suggest_borrow2`, `suggest_borrow3`, `suggest_borrow4`, `suggest_borrow5`, `suggest_ref`, `suggest_nothing`, `drop`, `drop`, `probably_suggest_borrow`, `have_to_suggest_ref`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::rc::Rc`, standard library paths, `Rc` shared ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 14 error. Representative markers: L7: `//~^ ERROR`; L13: `//~^ ERROR`; L20: `//~^ ERROR`; L28: `//~^ ERROR`. Additional markers continue through the file.
