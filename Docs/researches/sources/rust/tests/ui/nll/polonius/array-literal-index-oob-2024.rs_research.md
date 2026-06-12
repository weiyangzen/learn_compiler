# Research: sources/rust/tests/ui/nll/polonius/array-literal-index-oob-2024.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This test used to ICE under `-Zpolonius=next` when computing loan liveness and taking kills into account during reachability traversal of the localized constraint graph. Originally from another test but on edition 2024, as seen in issue #135646. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ compile-flags: -Zpolonius=next`; `@ edition: 2024`; `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
