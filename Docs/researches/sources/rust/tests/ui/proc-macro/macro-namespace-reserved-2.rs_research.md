# Research: sources/rust/tests/ui/proc-macro/macro-namespace-reserved-2.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `my_macro!(); //ERROR can't use a procedural macro...`, `my_macro_attr!(); //ERROR cannot find macro...`, `crate::my_macro_attr!(); //ERROR can't use a...`. The file has 57 line(s) and 2356 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `my_macro`, `my_macro_attr`, `my_macro_derive`, `check_bang1`, `check_bang2`, `check_bang3`, `check_attr1`, `check_attr2`, `check_attr3`
- structs: `CheckDerive1`, `CheckDerive2`, `CheckDerive3`
- proc-macro entry points: `my_macro`, `my_macro_attr`, `my_macro_derive`
- crate attributes: `crate_type = "proc-macro"`
- item attributes: `proc_macro`, `proc_macro_attribute`, `proc_macro_derive(MyTrait)`, `my_macro`, `crate::my_macro`, `my_macro_attr`, `MyTrait`, `derive(my_macro)`, `derive(crate::my_macro)`, `derive(my_macro_attr)`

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

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `my_macro!(); //ERROR can't use a procedural macro from the same crate that defines it`; `my_macro_attr!(); //ERROR cannot find macro `my_macro_attr` in this scope`; `crate::my_macro_attr!(); //ERROR can't use a procedural macro from the same crate that...`; `ERROR expected macro, found attribute macro `crate::my_macro_attr``; `MyTrait!(); //ERROR cannot find macro `MyTrait` in this scope`; `crate::MyTrait!(); //ERROR can't use a procedural macro from the same crate that...`; ... .
