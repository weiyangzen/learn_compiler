# Research: sources/rust/tests/ui/nll/issue-57280-1-flipped.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This test should compile, as the lifetimes in matches don't really matter. We currently use contravariance when checking the type of match arms. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 1 `impl` block(s); 2 `const` item(s): `C`, `C`; 2 `fn` item(s): `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L18: `//~^ ERROR lifetime may not live long enough`.
