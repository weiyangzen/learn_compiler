# Research: sources/rust/tests/ui/modules/super-at-crate-root.rs

## Purpose
This UI test exercises module resolution, file loading, and path visibility behavior through `super-at-crate-root`. The leading in-file note says: ! Check that 'super' keyword used at the crate root (top-level) results in a compilation error. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Imported APIs/crates include `super::f`.
- Size signal: 7 total line(s), 4 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `super::f`.

## Integration Points
The test integrates with module loader, name resolution, visibility, and source-file span reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR too many leading 'super' keywords`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
