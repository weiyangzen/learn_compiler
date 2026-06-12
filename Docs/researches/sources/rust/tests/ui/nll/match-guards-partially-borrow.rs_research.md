# Research: sources/rust/tests/ui/nll/match-guards-partially-borrow.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that a (partially) mutably borrowed place can be matched on, so long as we don't have to read any values that are mutably borrowed to determine which arm to take. Test that we don't allow mutating the value being matched on in a way that changes which patterns it matches, until we have chosen an arm. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
29 `fn` item(s): `ok_mutation_in_if_guard`, `ok_mutation_in_if_let_guard`, `ok_mutation_in_if_guard2`, `ok_mutation_in_if_let_guard2`, `ok_mutation_in_if_guard4`, `ok_mutation_in_if_let_guard4`, `ok_indirect_mutation_in_if_guard`, `ok_indirect_mutation_in_if_let_guard`, `mutation_invalidates_pattern_in_if_guard`, `mutation_invalidates_pattern_in_if_let_guard`, `mutation_invalidates_previous_pattern_in_if_guard`, `mutation_invalidates_previous_pattern_in_if_let_guard`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, early `return` paths, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 18 error. Representative markers: L98: `//~ ERROR`; L109: `//~ ERROR`; L121: `//~ ERROR`; L133: `//~ ERROR`. Additional markers continue through the file.
