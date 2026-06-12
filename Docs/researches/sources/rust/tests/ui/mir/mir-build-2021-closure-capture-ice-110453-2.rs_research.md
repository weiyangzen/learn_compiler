# Research: sources/rust/tests/ui/mir/mir-build-2021-closure-capture-ice-110453-2.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior through `mir-build-2021-closure-capture-ice-110453-2`. The leading in-file note says: ICE in mir building with captured value of unresolved type. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function dup`, `impl Fn(i32) -> i32) -> impl Fn(as_str) -> i32`.
- Attributes visible in the source include `#![crate_type="lib"]`.
- Size signal: 12 total line(s), 9 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include move closures.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Edition/test mode directives: `edition:2021`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.

## Test/Build Signals
- Harness directives present: `edition:2021`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot find type 'as_str' in this scope`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
