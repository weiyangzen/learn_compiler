# Research: sources/rust/tests/ui/proc-macro/ambiguous-builtin-attrs.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#![feature(decl_macro)] //ERROR `feature` is ambiguous`, `#[repr(C)] //ERROR `repr` is ambiguous`, `#[cfg_attr(true, repr(C))] //ERROR `repr` is ambiguous`. The file has 40 line(s) and 948 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `test`, `bench`, `non_macro_expanded_location`, `main`, `builtin_renamed`
- structs: `S`, `SCond`
- crate attributes: `feature(decl_macro)`
- item attributes: `repr(C)`, `cfg_attr(true, repr(C))`, `test`, `bench`, `allow(unused)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `builtin_attrs`, `builtin_attrs::*`, `builtin_attrs::{bench, test}`, `deny as allow`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#![feature(decl_macro)] //ERROR `feature` is ambiguous`; `#[repr(C)] //ERROR `repr` is ambiguous`; `#[cfg_attr(true, repr(C))] //ERROR `repr` is ambiguous`; `ERROR `repr` is ambiguous`; `ERROR attribute should be applied to a struct, enum, or union`; `NonExistent; //ERROR cannot find value `NonExistent` in this scope`; ... .
