# Research: sources/rust/tests/ui/proc-macro/macro-namespace-reserved.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `macro my_macro() {} //ERROR the name `my_macro` is...`, `macro my_macro_attr() {} //ERROR the name...`, `macro MyTrait() {} //ERROR the name `MyTrait` is...`. The file has 38 line(s) and 897 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `my_macro`, `my_macro_attr`, `my_macro_derive`, `foo`, `SameName`
- proc-macro entry points: `my_macro`, `my_macro_attr`, `my_macro_derive`, `foo`, `SameName`
- crate attributes: `feature(decl_macro)`, `crate_type = "proc-macro"`
- item attributes: `proc_macro`, `proc_macro_attribute`, `proc_macro_derive(MyTrait)`, `proc_macro_derive(SameName)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- Uses `proc_macro`, `proc_macro::*`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `macro my_macro() {} //ERROR the name `my_macro` is defined multiple times`; `macro my_macro_attr() {} //ERROR the name `my_macro_attr` is defined multiple times`; `macro MyTrait() {} //ERROR the name `MyTrait` is defined multiple times`; `ERROR the name `SameName` is defined multiple times`.
