# Research: sources/rust/tests/ui/privacy/where-pub-type-impls-priv-trait.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `WARNING trait `PrivTr` is more private than the item...`, `WARNING trait `PrivTr` is more private than the item...`, `WARNING trait `PrivTr` is more private than the item...`. The file has 56 line(s) and 977 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`
- structs: `PrivTy`, `PubTy`, `PubTyGeneric`, `S`
- enums: `E`
- traits: `PrivTr`, `PubTr`, `PubTrWithAssocTy`
- crate attributes: `crate_type = "lib"`, `allow(incomplete_features)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `WARNING trait `PrivTr` is more private than the item `S``; `WARNING trait `PrivTr` is more private than the item `E``; `WARNING trait `PrivTr` is more private than the item `f``; `WARNING trait `PrivTr` is more private than the item `S::f``.
