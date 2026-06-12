# Research: sources/rust/tests/ui/privacy/projections2.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub type Leak = Priv; //WARN: `Priv` is more private...`, `ERROR: private associated type `Trait3::A` in public...`, `ERROR: private trait `Trait3` in public interface`. The file has 38 line(s) and 681 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `check4`, `main`
- structs: `Priv`
- traits: `Trait3`, `Trait4`, `Trait`
- modules: `m`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `super::*`, `m::*`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub type Leak = Priv; //WARN: `Priv` is more private than the item `Leak``; `ERROR: private associated type `Trait3::A` in public interface`; `ERROR: private trait `Trait3` in public interface`.
