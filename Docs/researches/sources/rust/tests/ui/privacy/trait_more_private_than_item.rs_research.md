# Research: sources/rust/tests/ui/privacy/trait_more_private_than_item.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `WARNING trait `Private<<Self as Public>::P, <Self as...`. The file has 21 line(s) and 444 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `call`, `call_inner`, `main`
- traits: `Private`, `Public`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std::any::Any`, `std::any::TypeId`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `WARNING trait `Private<<Self as Public>::P, <Self as Public>::R>` is more private than...`.
