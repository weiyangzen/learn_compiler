# Research: sources/rust/tests/ui/proc-macro/auxiliary/included-file.txt

## Purpose
Text fixture consumed by neighboring proc-macro tests; it anchors include/read behavior rather than defining Rust items. The file has 1 line(s) and 23 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- No Rust API items detected; fixture content preview: `Included file contents`

## Control Flow
- The fixture supplies 1 line(s) of literal text to consumers; there is no Rust execution path inside this file.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Changing literal text can alter include-span or token-content expectations in dependent proc-macro tests.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
