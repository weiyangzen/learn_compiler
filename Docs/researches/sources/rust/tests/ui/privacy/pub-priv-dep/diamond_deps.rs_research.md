# Research: sources/rust/tests/ui/privacy/pub-priv-dep/diamond_deps.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `NOTE: compiletest does not support deduplicating...`, `ERROR type `diamond_priv_dep::SharedInType` from...`. The file has 48 line(s) and 1427 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `leaks_priv`, `leaks_pub`
- structs: `PrivInStruct`, `PubInStruct`
- crate attributes: `crate_type = "lib"`, `deny(exported_private_dependencies)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- Uses `diamond_priv_dep`, `diamond_pub_dep`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `NOTE: compiletest does not support deduplicating shared dependencies.`; `ERROR type `diamond_priv_dep::SharedInType` from private dependency 'diamond_priv_dep'...`.
