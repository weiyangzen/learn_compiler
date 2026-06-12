# Research: sources/rust/tests/ui/proc-macro/pub-at-crate-root.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `pub mod a { //ERROR `proc-macro` crate types...`, `ERROR: must currently reside in the root of the crate`, `ERROR: functions tagged with `#[proc_macro_derive]`...`. The file has 22 line(s) and 535 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `bar`
- modules: `a`
- proc-macro entry points: `bar`
- crate attributes: `crate_type = "proc-macro"`
- item attributes: `proc_macro_derive(B)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- Uses `proc_macro`, `proc_macro::TokenStream`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub mod a { //ERROR `proc-macro` crate types currently cannot export any items`; `ERROR: must currently reside in the root of the crate`; `ERROR: functions tagged with `#[proc_macro_derive]` must be `pub``.
