# Research: sources/rust/tests/ui/privacy/where-priv-type.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `WARNING type `PrivTy` is more private than the item `S``, `WARNING type `PrivTy` is more private than the item `E``, `WARNING type `PrivTy` is more private than the item `f``. The file has 77 line(s) and 1487 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `assoc_fn`, `my_const_fn`
- structs: `PrivTy`, `PubTy`, `PubTyGeneric`, `S`, `Const`
- enums: `E`
- traits: `PrivTr`, `PubTr`, `PubTrWithAssocTy`, `Trait`
- crate attributes: `crate_type = "lib"`, `feature(generic_const_exprs)`, `allow(incomplete_features)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `WARNING type `PrivTy` is more private than the item `S``; `WARNING type `PrivTy` is more private than the item `E``; `WARNING type `PrivTy` is more private than the item `f``; `WARNING type `PrivTy` is more private than the item `S::f``; `ERROR private type`.
