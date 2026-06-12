# Research: sources/rust/tests/ui/proc-macro/invalid-attributes.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR malformed `proc_macro` attribute`, `NOTE didn't expect any arguments here`, `ERROR malformed `proc_macro_attribute` attribute`. The file has 38 line(s) and 1148 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `a`, `c`, `d`, `e`, `g`, `h`
- proc-macro entry points: `c`, `d`, `g`, `h`
- crate attributes: `crate_type = "proc-macro"`
- item attributes: `proc_macro = "test"`, `proc_macro()`, `proc_macro(x)`, `proc_macro_attribute = "test"`, `proc_macro_attribute()`, `proc_macro_attribute(x)`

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
- Expected diagnostics include: `ERROR malformed `proc_macro` attribute`; `NOTE didn't expect any arguments here`; `ERROR malformed `proc_macro_attribute` attribute`.
