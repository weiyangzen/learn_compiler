# Research: sources/rust/tests/ui/nll/unexpected-inference-var-ice-116599.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: ICE unexpected inference var issue: rust-lang/rust#116599

## Important APIs/Data Structures
4 `trait` item(s): `EvaluateConstMethods`, `TraitWithConstMethods`, `ConstFn`, `Contains`; 4 `struct` item(s): `ContainsData1`, `Data1`, `Data2`, `Data3`; 1 `impl` block(s); 4 `type` item(s): `Trait`, `Method1`, `Method2`, `Body`; 3 `const` item(s): `DATA_3`, `ITEM`, `ITEM`; 1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
