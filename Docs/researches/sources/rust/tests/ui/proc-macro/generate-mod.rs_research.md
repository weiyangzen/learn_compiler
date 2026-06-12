# Research: sources/rust/tests/ui/proc-macro/generate-mod.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `generate_mod::check!(); //ERROR cannot find type...`, `ERROR cannot find type `Outer` in this scope`, `#[generate_mod::check_attr] //ERROR cannot find type...`. The file has 35 line(s) and 1382 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `inner_block`, `main`
- structs: `FromOutside`, `S`, `Z`, `InnerZ`, `W`
- item attributes: `generate_mod::check_attr`, `derive(generate_mod::CheckDerive)`, `derive(generate_mod::CheckDeriveLint)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `generate_mod`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `generate_mod::check!(); //ERROR cannot find type `FromOutside` in this scope`; `ERROR cannot find type `Outer` in this scope`; `#[generate_mod::check_attr] //ERROR cannot find type `FromOutside` in this scope`; `ERROR cannot find type `OuterAttr` in this scope`; `#[derive(generate_mod::CheckDerive)] //ERROR cannot find type `FromOutside` in this scope`; `ERROR cannot find type `OuterDerive` in this scope`; ... .
