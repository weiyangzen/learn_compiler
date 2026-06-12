# Research: sources/rust/tests/ui/nll/ty-outlives/impl-trait-captures.rs

## Purpose
NLL type-outlives and well-formedness UI test focused on `impl-trait-captures`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 1 `impl` block(s); 2 `fn` item(s): `foo`, `main`. lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zverbose-internals`. Inline compiletest diagnostics include 1 error. Representative markers: L12: `//~^ ERROR captures lifetime that does not appear in bounds`.
