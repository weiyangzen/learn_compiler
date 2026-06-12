# Research: sources/rust/tests/ui/privacy/private-variant-reexport.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub use ::E::V; //ERROR `V` is only public within...`, `pub use ::E::{V}; //ERROR `V` is only public within...`, `pub use ::E::V::{self}; //ERROR unresolved import...`. The file has 23 line(s) and 495 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- enums: `E`
- modules: `m1`, `m2`, `m3`, `m4`
- item attributes: `deny(unused_imports)`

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
- Expected diagnostics include: `pub use ::E::V; //ERROR `V` is only public within the crate, and cannot be re-exported...`; `pub use ::E::{V}; //ERROR `V` is only public within the crate, and cannot be re-...`; `pub use ::E::V::{self}; //ERROR unresolved import `E::V``; `ERROR glob import doesn't reexport anything`; `ERROR unused import: `::E::*``.
