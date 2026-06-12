# Research: sources/rust/tests/ui/privacy/pub-priv-dep/priv-dep-issue-122756.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics. The file has 12 line(s) and 377 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `baz`
- crate attributes: `deny(exported_private_dependencies)`, `crate_type = "rlib"`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.

## Dependencies
- Uses `bar`, `foo`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
