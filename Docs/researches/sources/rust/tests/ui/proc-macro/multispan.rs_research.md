# Research: sources/rust/tests/ui/proc-macro/multispan.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `hello!(hi); //ERROR hello to you, too!`, `hello!(hi hi); //ERROR hello to you, too!`, `hello!(hi hi hi); //ERROR hello to you, too!`. The file has 25 line(s) and 689 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `multispan`, `multispan::hello`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `hello!(hi); //ERROR hello to you, too!`; `hello!(hi hi); //ERROR hello to you, too!`; `hello!(hi hi hi); //ERROR hello to you, too!`; `hello!(hi hey hi yo hi beep beep hi hi); //ERROR hello to you, too!`; `hello!(hi there, hi how are you? hi... hi.); //ERROR hello to you, too!`; `hello!(whoah. hi di hi di ho); //ERROR hello to you, too!`; ... .
