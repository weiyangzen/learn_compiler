# Research: sources/rust/tests/ui/privacy/private-inferred-type-2.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `m::Pub::get_priv; //ERROR type `Priv` is private`, `m::Pub::static_method; //ERROR type `Priv` is private`, `ext::Pub::static_method; //ERROR type `ext::Priv` is...`. The file has 20 line(s) and 473 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `get_priv`, `static_method`, `main`
- structs: `Priv`, `Pub`
- modules: `m`
- crate attributes: `allow(private_interfaces)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `ext`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `m::Pub::get_priv; //ERROR type `Priv` is private`; `m::Pub::static_method; //ERROR type `Priv` is private`; `ext::Pub::static_method; //ERROR type `ext::Priv` is private`.
