# Research: sources/rust/tests/ui/privacy/restricted/struct-literal-field.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `S { x: 0 }; //ERROR private`. The file has 20 line(s) and 294 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `main`
- structs: `S`
- modules: `foo`, `bar`
- crate attributes: `allow(warnings)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `foo::bar::S`, `crate::foo::bar::S`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `S { x: 0 }; //ERROR private`.
