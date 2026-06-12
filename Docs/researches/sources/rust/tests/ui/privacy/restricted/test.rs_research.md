# Research: sources/rust/tests/ui/privacy/restricted/test.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub(super) use foo::bar::f as g; //ERROR cannot be...`, `use foo::bar::f; //ERROR private`, `S::default().x; //ERROR private`. The file has 53 line(s) and 1255 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `g`, `main`
- structs: `S`
- modules: `foo`, `bar`, `pathological`, `m1`, `m2`
- crate attributes: `allow(warnings)`
- item attributes: `derive(Default)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `pub_restricted`, `foo::bar::S`, `foo::bar::f`, `pub_restricted::Universe`, `pub_restricted::Crate`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub(super) use foo::bar::f as g; //ERROR cannot be re-exported`; `use foo::bar::f; //ERROR private`; `S::default().x; //ERROR private`; `S::default().f(); //ERROR private`; `S::g(); //ERROR private`; `use pub_restricted::Crate; //ERROR private`; ... .
