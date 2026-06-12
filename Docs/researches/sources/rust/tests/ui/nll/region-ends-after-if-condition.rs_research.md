# Research: sources/rust/tests/ui/nll/region-ends-after-if-condition.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Basic test for liveness constraints: the region (`R1`) that appears in the type of `p` includes the points after `&v[0]` up to (but not including) the call to `use_x`. The `else` branch is not included.

## Important APIs/Data Structures
1 `struct` item(s): `MyStruct`; 3 `fn` item(s): `foo1`, `foo2`, `main`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: associated types/constants.

## Control Flow
The test exercises `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L27: `//~^ ERROR [E0502]`.
