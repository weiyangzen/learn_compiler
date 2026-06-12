# Research: sources/rust/tests/ui/proc-macro/crate-attrs-multiple.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior. The file has 14 line(s) and 292 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- crate attributes: `feature(custom_inner_attributes)`, `feature(prelude_import)`, `test_macros::identity_attr`, `rustfmt::skip`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
