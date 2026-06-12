# Research: sources/rust/tests/ui/privacy/ufc-method-call.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `[same_name]ERROR associated function `foo` is private`, `[different_name]ERROR no associated function or...`. The file has 30 line(s) and 776 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo`, `bar`, `main`
- structs: `A`, `B`, `Foo`
- modules: `test`
- item attributes: `cfg(same_name)`, `cfg(different_name)`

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
- Expected diagnostics include: `[same_name]ERROR associated function `foo` is private`; `[different_name]ERROR no associated function or constant named `foo` found for struct...`.
