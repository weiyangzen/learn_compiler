# Research: sources/rust/tests/ui/nll/closure-access-spans.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `closure-access-spans`. The leading in-file note says: check that accesses due to a closure capture give a special note. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function closure_imm_capture_conflict`, `function closure_mut_capture_conflict`, `function closure_unique_capture_conflict`, `function closure_copy_capture_conflict`, `function closure_move_capture_conflict`, `function closure_imm_capture_moved`, `function closure_mut_capture_moved`, `function closure_unique_capture_moved`, `function closure_move_capture_moved`, `function main`, `function use_mut`, `function use_ref`, `trait Fake`, `impl Fake for T`.
- Notable language/library signals include String values.
- Size signal: 58 total line(s), 46 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, move closures, closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Edition/test mode directives: `edition:2015..2021`.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.

## Test/Build Signals
- Harness directives present: `edition:2015..2021`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
