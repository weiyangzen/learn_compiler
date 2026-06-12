# Research: sources/rust/tests/ui/privacy/restricted/decl-macros.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub(self) struct B {} //ERROR visibilities can only...`, `pub(in crate::m) struct C {} //ERROR visibilities...`. The file has 15 line(s) and 329 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `A`, `B`, `C`
- modules: `m`, `n`
- crate attributes: `feature(decl_macro)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub(self) struct B {} //ERROR visibilities can only be restricted to ancestor modules`; `pub(in crate::m) struct C {} //ERROR visibilities can only be restricted to ancestor...`.
