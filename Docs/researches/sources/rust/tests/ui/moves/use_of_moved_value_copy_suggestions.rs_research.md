# Research: sources/rust/tests/ui/moves/use_of_moved_value_copy_suggestions.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `use_of_moved_value_copy_suggestions`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function duplicate_t`, `function duplicate_opt`, `function duplicate_tup1`, `function duplicate_tup2`, `function duplicate_custom`, `function clone`, `function duplicate_custom_1`, `function duplicate_custom_2`, `function duplicate_custom_3`, `function duplicate_custom_4`, `function existing_colon`, `function existing_colon_in_where`, `function main`, `struct S`, `trait Trait`, `trait A`, `trait B`, `type alias parameter`, ...
- Attributes visible in the source include `#![allow(dead_code)]`, `#[rustfmt::skip]`.
- Notable language/library signals include Option types, where clauses.
- Size signal: 89 total line(s), 74 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include conditional branches, for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `run-rustfix`.
- Expected diagnostic annotations found: 6 distinct annotation(s). Representative annotations: `HELP consider restricting type parameter 'T'`; `HELP if 'T' implemented 'Clone', you could clone the value`; `ERROR use of moved value: 't'`; `HELP consider restricting type parameters`; `HELP consider further restricting`; ...
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
