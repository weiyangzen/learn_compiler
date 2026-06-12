# Research: sources/rust/tests/ui/privacy/private-type-in-interface.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `fn f(_: m::Alias) {} //ERROR type `Priv` is private`, `ERROR type `Priv` is private`, `fn f_ext(_: ext::Alias) {} //ERROR type `ext::Priv`...`. The file has 30 line(s) and 904 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `f_ext`, `g`, `g_ext`, `main`
- structs: `Priv`
- traits: `Trait`, `Tr1`, `Tr2`
- modules: `m`
- crate attributes: `allow(warnings)`, `allow(private_interfaces)`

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
- Expected diagnostics include: `fn f(_: m::Alias) {} //ERROR type `Priv` is private`; `ERROR type `Priv` is private`; `fn f_ext(_: ext::Alias) {} //ERROR type `ext::Priv` is private`; `ERROR type `ext::Priv` is private`; `impl m::Alias {} //ERROR type `Priv` is private`; `impl Tr1 for ext::Alias {} //ERROR type `ext::Priv` is private`; ... .
