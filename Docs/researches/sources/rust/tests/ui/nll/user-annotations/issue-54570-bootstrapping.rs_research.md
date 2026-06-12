# Research: sources/rust/tests/ui/nll/user-annotations/issue-54570-bootstrapping.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: This test is reduced from a scenario pnkfelix encountered while bootstrapping the compiler. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
3 `struct` item(s): `Spanned`, `VariantKind`, `Span`; 1 `type` item(s): `Variant`; 2 `fn` item(s): `variant_to_span`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, method or function calls, moves/assignments.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
