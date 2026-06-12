# Research: sources/rust/tests/ui/proc-macro/attribute.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR malformed `proc_macro_derive` attribute`, `NOTE expected this to be a list`, `NOTE for more information, visit`. The file has 106 line(s) and 3807 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, `foo9`, `foo10`, `foo11`, `foo12`, `foo13`, `foo14`, `foo15`
- proc-macro entry points: `foo1`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, `foo9`, `foo10`, `foo11`, `foo12`, `foo13`, `foo14`, `foo15`, `foo16`
- crate attributes: `crate_type = "proc-macro"`
- item attributes: `proc_macro_derive`, `proc_macro_derive = ""`, `proc_macro_derive(d3, a, b)`, `proc_macro_derive(d4, attributes(a), b)`, `proc_macro_derive("a")`, `proc_macro_derive(d6 = "")`, `proc_macro_derive(m::d7)`, `proc_macro_derive(d8(a))`, `proc_macro_derive(self)`, `proc_macro_derive(PartialEq)`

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
- Expected diagnostics include: `ERROR malformed `proc_macro_derive` attribute`; `NOTE expected this to be a list`; `NOTE for more information, visit`; `NOTE the only valid argument here is `attributes``; `NOTE didn't expect any arguments here`; `NOTE didn't expect a literal here`; ... .
