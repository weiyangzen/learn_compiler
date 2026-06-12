# Research: sources/rust/tests/ui/privacy/projections.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub type Leak = Priv; //WARN: `Priv` is more private...`, `ERROR: `Priv` is private`, `ERROR: private type `Priv` in public interface`. The file has 60 line(s) and 941 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `check`, `check2`, `check3`, `check4`, `main`
- structs: `Priv`
- traits: `Trait`, `Trait2`, `Trait3`, `Trait4`
- modules: `m`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub type Leak = Priv; //WARN: `Priv` is more private than the item `Leak``; `ERROR: `Priv` is private`; `ERROR: private type `Priv` in public interface`.
