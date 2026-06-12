# Research: sources/rust/tests/ui/proc-macro/call-deprecated.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#[call_deprecated::attr] //WARN use of deprecated macro`, `#[call_deprecated::attr_remove] //WARN use of...`. The file has 34 line(s) and 760 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `First`, `Second`, `Third`, `Fourth`
- modules: `bar`
- item attributes: `allow(deprecated)`, `call_deprecated::attr`, `call_deprecated::attr_remove`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `call_deprecated`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#[call_deprecated::attr] //WARN use of deprecated macro`; `#[call_deprecated::attr_remove] //WARN use of deprecated macro`.
