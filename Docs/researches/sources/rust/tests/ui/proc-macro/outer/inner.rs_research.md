# Research: sources/rust/tests/ui/proc-macro/outer/inner.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior. The file has 1 line(s) and 66 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- No Rust API items detected; fixture content preview: `//@ ignore-auxiliary (used by `../attributes-on-modules-fail.rs`)`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
