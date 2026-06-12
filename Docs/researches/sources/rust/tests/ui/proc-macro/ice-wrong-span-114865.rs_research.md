# Research: sources/rust/tests/ui/proc-macro/ice-wrong-span-114865.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `foo!("字"); //ERROR 1 positional argument in format...`, `foo!("r字字"); //ERROR 1 positional argument in format...`, `foo2!("字"); //ERROR 1 positional argument in format...`. The file has 25 line(s) and 1090 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `ice_wrong_span_114865`, `ice_wrong_span_114865::{foo, foo2, foo3, foo4}`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `foo!("字"); //ERROR 1 positional argument in format string, but no arguments were given`; `foo!("r字字"); //ERROR 1 positional argument in format string, but no arguments were given`; `foo2!("字"); //ERROR 1 positional argument in format string, but no arguments were given`; `foo2!("r字字"); //ERROR 1 positional argument in format string, but no arguments were given`; `foo3!(r"abc" 字); //ERROR 1 positional argument in format string, but no arguments were...`; `foo4!(r##"abcd"## 字); //ERROR 1 positional argument in format string, but no arguments...`.
