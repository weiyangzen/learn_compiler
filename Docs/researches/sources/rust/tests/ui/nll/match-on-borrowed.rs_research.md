# Research: sources/rust/tests/ui/nll/match-on-borrowed.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that a (partially) mutably borrowed place can be matched on, so long as we don't have to read any values that are mutably borrowed to determine which arm to take. Test that we don't allow mutating the value being matched on in a way that changes which patterns it matches, until we have chosen an arm. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `struct` item(s): `A`; 2 `enum` item(s): `E`, `Never`; 9 `fn` item(s): `struct_example`, `indirect_struct_example`, `underscore_example`, `enum_example`, `indirect_enum_example`, `match_on_muatbly_borrowed_ref`, `match_on_borrowed`, `never_init`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 4 error. Representative markers: L48: `//~^ ERROR`; L62: `//~^ ERROR`; L82: `//~^ ERROR`; L93: `//~ ERROR`.
