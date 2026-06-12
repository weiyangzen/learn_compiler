# Research: sources/rust/tests/ui/nll/enum-drop-access.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Dropping opt could access the value behind the reference, It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `enum` item(s): `DropOption`; 1 `impl` block(s); 6 `fn` item(s): `drop`, `drop_enum`, `optional_drop_enum`, `optional_tuple`, `different_variants`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L13: `//~ ERROR`; L22: `//~ ERROR`.
