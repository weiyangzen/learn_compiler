# Research: sources/rust/tests/ui/privacy/unresolved-trait-impl-item.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `async fn unresolved(&self) {} //ERROR method...`, `async fn RESOLVED_WRONG() {} //ERROR doesn't match...`. The file has 15 line(s) and 349 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `resolved`, `unresolved`, `RESOLVED_WRONG`, `main`
- traits: `MyTrait`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `async fn unresolved(&self) {} //ERROR method `unresolved` is not a member of trait...`; `async fn RESOLVED_WRONG() {} //ERROR doesn't match its trait `MyTrait``.
