# Research: sources/rust/tests/ui/proc-macro/proc-macro-deprecated-attr.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior. The file has 17 line(s) and 394 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `test_compile_without_warning_with_deprecated`
- crate attributes: `deny(deprecated)`, `crate_type = "proc-macro"`
- item attributes: `proc_macro`, `deprecated(since = "1.0.0", note = "test")`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.

## Dependencies
- Uses `proc_macro`, `proc_macro::*`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
