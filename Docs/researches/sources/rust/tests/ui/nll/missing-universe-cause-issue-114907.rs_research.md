# Research: sources/rust/tests/ui/nll/missing-universe-cause-issue-114907.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This is a non-regression test for issue #114907 where an ICE happened because of missing `UniverseInfo`s accessed during diagnostics. A couple notes: - the `FnOnce` bounds need an arg that is a reference - a custom `Drop` is needed somewhere in the type that `accept` returns, to create universes It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Role`; 2 `struct` item(s): `HandshakeCallback`, `Handshake`; 2 `impl` block(s); 2 `type` item(s): `Inner`, `Inner`; 3 `fn` item(s): `drop`, `accept`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ check-fail`. Inline compiletest diagnostics include 6 error. Representative markers: L34: `//~^ ERROR implementation of `FnOnce` is not general enough`; L35: `//~| ERROR implementation of `FnOnce` is not general enough`; L36: `//~| ERROR implementation of `FnOnce` is not general enough`; L37: `//~| ERROR implementation of `FnOnce` is not general enough`. Additional markers continue through the file.
