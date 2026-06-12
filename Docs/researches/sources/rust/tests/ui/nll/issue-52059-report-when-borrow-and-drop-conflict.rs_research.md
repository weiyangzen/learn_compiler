# Research: sources/rust/tests/ui/nll/issue-52059-report-when-borrow-and-drop-conflict.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: rust-lang/rust#52059: Regardless of whether you are moving out of a Drop type or just introducing an inadvertent alias via a borrow of one of its fields, it is useful to be reminded of the significance of the fact that the type implements Drop. It stresses move tracking and use-after-move diagnostics.

## Important APIs/Data Structures
1 `struct` item(s): `S`; 1 `impl` block(s); 5 `fn` item(s): `finish_1`, `finish_2`, `finish_3`, `finish_4`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 4 error. Representative markers: L13: `//~^^ ERROR borrow may still be in use when destructor runs`; L18: `//~^^ ERROR borrow may still be in use when destructor runs`; L23: `//~^^ ERROR borrow may still be in use when destructor runs`; L28: `//~^^ ERROR cannot move out of type `S<'_>`, which implements the `Drop` trait`.
