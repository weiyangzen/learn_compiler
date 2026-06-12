# Research: sources/rust/tests/ui/proc-macro/bad-projection.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR the trait bound `(): Project` is not satisfied`, `ERROR function is expected to take 1 argument, but...`. The file has 19 line(s) and 515 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `uwu`
- traits: `Project`
- proc-macro entry points: `uwu`
- crate attributes: `crate_type = "proc-macro"`, `allow(warnings)`
- item attributes: `proc_macro`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- Uses `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR the trait bound `(): Project` is not satisfied`; `ERROR function is expected to take 1 argument, but it takes 0 arguments`.
