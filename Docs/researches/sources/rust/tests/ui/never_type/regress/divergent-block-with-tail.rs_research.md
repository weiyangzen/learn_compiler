# Research: sources/rust/tests/ui/never_type/regress/divergent-block-with-tail.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `divergent-block-with-tail`. The leading in-file note says: Rust briefly used to allow blocks with divergent statements to type check as '!', even if they. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function g`, `function f`, `function main`, `type alias check`, `type alias information`.
- Size signal: 21 total line(s), 17 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, conditional branches, explicit returns, panic paths.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Edition/test mode directives: `edition:2015..2021`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.

## Test/Build Signals
- Harness directives present: `edition:2015..2021`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR mismatched types`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
