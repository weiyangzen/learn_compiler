# Research: sources/rust/tests/ui/nll/issue-67007-escaping-data.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for issue #67007 Ensures that we show information about the specific regions involved Covariant over 'a, invariant over 'tcx

## Important APIs/Data Structures
2 `struct` item(s): `FnCtxt`, `Consumer`; 2 `impl` block(s); 4 `fn` item(s): `use_it`, `bad_method`, `use_fcx`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, raw pointers/casts, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L16: `//~ ERROR lifetime may not live long enough`.
