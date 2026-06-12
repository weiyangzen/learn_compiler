# Research: sources/rust/tests/ui/moves/suggest-clone-when-some-obligation-is-unmet.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `suggest-clone-when-some-obligation-is-unmet`. The leading in-file note says: Issue #109429. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function build_hasher`, `function hashmap_copy`, `function make_map`, `function main`, `struct Hash128_1`, `type alias Hasher`, `impl BuildHasher for Hash128_1`.
- Attributes visible in the source include `#![allow(unused)]`.
- Imported APIs/crates include `std::collections::hash_map::DefaultHasher`, `std::collections::HashMap`, `std::hash::BuildHasher`, `std::hash::Hash`.
- Notable language/library signals include String values, where clauses.
- Size signal: 28 total line(s), 23 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::collections::hash_map::DefaultHasher`; `std::collections::HashMap`; `std::hash::BuildHasher`; `std::hash::Hash`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `run-rustfix`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
