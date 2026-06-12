# Research: sources/rust/tests/ui/privacy/private-inferred-type-3.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `ERROR type `fn() {ext::priv_fn}` is private`, `ERROR static `ext::PRIV_STATIC` is private`, `ERROR type `ext::PrivEnum` is private`. The file has 16 line(s) and 605 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- crate attributes: `feature(decl_macro)`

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
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR type `fn() {ext::priv_fn}` is private`; `ERROR static `ext::PRIV_STATIC` is private`; `ERROR type `ext::PrivEnum` is private`; `ERROR type `fn() {<u8 as ext::PrivTrait>::method}` is private`; `ERROR type `fn(u8) -> ext::PrivTupleStruct {ext::PrivTupleStruct}` is private`; `ERROR type `fn(u8) -> PubTupleStruct {PubTupleStruct}` is private`; ... .
