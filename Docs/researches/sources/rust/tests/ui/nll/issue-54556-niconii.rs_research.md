# Research: sources/rust/tests/ui/nll/issue-54556-niconii.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This is a reduction of a concrete test illustrating a case that was annoying to Rust developer niconii (see comment thread on #21114). With resolving issue #54556, pnkfelix hopes that the new diagnostic output produced by NLL helps to *explain* the semantic significance of temp drop order, and thus why inserting a semi-colon after the

## Important APIs/Data Structures
2 `struct` item(s): `Mutex`, `MutexGuard`; 3 `impl` block(s); 2 `fn` item(s): `lock`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Revision directives make the same source participate in multiple compile modes. The compile-only success path is intentional.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ revisions: edition2021 edition2024`; `@ [edition2021] edition: 2021`; `@ [edition2024] edition: 2024`; `@ [edition2024] check-pass`. Inline compiletest diagnostics include 1 error. Representative markers: L28: `//[edition2021]~^ ERROR: does not live long enough`.
