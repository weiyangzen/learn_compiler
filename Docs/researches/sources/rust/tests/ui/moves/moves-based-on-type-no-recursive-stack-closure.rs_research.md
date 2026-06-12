# Research: sources/rust/tests/ui/moves/moves-based-on-type-no-recursive-stack-closure.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `moves-based-on-type-no-recursive-stack-closure`. The leading in-file note says: Tests correct kind-checking of the reason stack closures without the :Copy. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function that`, `function innocent_looking_victim`, `function conspirator`, `function main`, `struct R`, `struct is`, `type alias of`.
- Notable language/library signals include printing, Box pointers, trait objects, where clauses.
- Size signal: 36 total line(s), 31 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, conditional branches, panic paths.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR: cannot borrow '*f' as mutable more than once at a time`; `ERROR borrow of moved value`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
