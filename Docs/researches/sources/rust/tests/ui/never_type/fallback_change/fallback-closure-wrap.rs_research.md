# Research: sources/rust/tests/ui/never_type/fallback_change/fallback-closure-wrap.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `fallback-closure-wrap`. The leading in-file note says: This is a minified example from Crater breakage observed when attempting to. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `function wrap`, `struct Closure`, `impl Closure<T>`.
- Imported APIs/crates include `std::marker::PhantomData`.
- Notable language/library signals include Box pointers, trait objects, PhantomData markers.
- Size signal: 29 total line(s), 24 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include explicit returns, breaks, question-mark propagation, panic paths, move closures, closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::marker::PhantomData`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.

## Test/Build Signals
- Harness directives present: `revisions: e2021 e2024`; `[e2021] edition: 2021`; `[e2024] edition: 2024`; `[e2021] check-pass`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `[e2024]~^ ERROR to return '()', but it returns '!'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
