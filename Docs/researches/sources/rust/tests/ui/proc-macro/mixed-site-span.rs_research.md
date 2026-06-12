# Research: sources/rust/tests/ui/proc-macro/mixed-site-span.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR cannot find type `ItemUse` in crate `$crate``, `ERROR use of undeclared label `'label_use``, `ERROR cannot find value `local_use` in this scope`. The file has 176 line(s) and 7368 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `ItemUse`
- macro_rules: `test`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `mixed_site_span`, `token_site_span`, `mixed_site_span::{proc_macro_rules, with_crate}`, `token_site_span::{ invoke_with_crate, invoke_with_ident, use_input_crate, use_mixed_crate, use_call_`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR cannot find type `ItemUse` in crate `$crate``; `ERROR use of undeclared label `'label_use``; `ERROR cannot find value `local_use` in this scope`; `local_def; //ERROR cannot find value `local_def` in this scope`; `invoke_with_crate!{input proc_macro_item} //ERROR unresolved import...`; `invoke_with_ident!{input proc_macro_item} //ERROR unresolved import...`; ... .
