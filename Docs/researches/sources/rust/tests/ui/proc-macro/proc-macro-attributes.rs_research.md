# Research: sources/rust/tests/ui/proc-macro/proc-macro-attributes.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#[B] //ERROR `B` is ambiguous`, `ERROR derive helper attribute is used before it is...`, `WARN this was previously accepted`. The file has 22 line(s) and 846 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `B`
- item attributes: `macro_use`, `B`, `C`, `B(D)`, `B(E = "foo")`, `B(arbitrary tokens)`, `derive(B)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `derive_b`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#[B] //ERROR `B` is ambiguous`; `ERROR derive helper attribute is used before it is introduced`; `WARN this was previously accepted`; `#[C] //ERROR cannot find attribute `C` in this scope`; `#[B(D)] //ERROR `B` is ambiguous`; `#[B(E = "foo")] //ERROR `B` is ambiguous`; ... .
