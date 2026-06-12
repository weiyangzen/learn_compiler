# Research: sources/rust/tests/ui/nll/ref-suggestion.rs

## Purpose
NLL borrow-checker UI regression test focused on `ref-suggestion`. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: pattern destructuring.

## Control Flow
The test exercises `match` expressions, method or function calls, moves/assignments.

## Dependencies
Explicit dependencies include `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 3 error. Representative markers: L4: `//~ ERROR use of moved value`; L8: `//~ ERROR use of moved value`; L16: `//~ ERROR use of partially moved value`.
