# Research: sources/rust/tests/ui/nll/move-subpaths-moves-root.rs

## Purpose
NLL borrow-checker UI regression test focused on `move-subpaths-moves-root`. It stresses move tracking and use-after-move diagnostics.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface.

## Control Flow
The test exercises method or function calls, moves/assignments, drop/destructor interaction.

## Dependencies
Explicit dependencies include `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L4: `//~ ERROR use of partially moved value`.
