# Research: sources/rust/tests/ui/nll/closure-requirements/region-lbr-anon-does-not-outlive-static.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `region-lbr-anon-does-not-outlive-static`. The leading in-file note says: Basic test for free regions in the NLL code. This test ought to. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function main`, `static u32`.
- Size signal: 14 total line(s), 10 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Compiler option dependencies: `compile-flags:-Zverbose-internals`.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.

## Test/Build Signals
- Harness directives present: `compile-flags:-Zverbose-internals`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR lifetime may not live long enough`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
