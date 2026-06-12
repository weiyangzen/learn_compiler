# Research: sources/rust/compiler/rustc_query_impl/src/error.rs

## Purpose

`error.rs` defines diagnostic and subdiagnostic data structures for rustc query overflow and query cycle reporting.

## Important APIs and Data Structures

- `QueryOverflow` reports query depth overflow and includes a recursion-limit help message.
- `QueryOverflowNote` describes the depth increase and query description.
- `CycleStack`, `StackCount`, `Alias`, and `CycleUsage` are subdiagnostics for cycle explanation.
- `Cycle` reports error `E0391` for query cycles.
- `NestedCycleBottom` and `NestedCycle` report an ICE when cycle printing itself encounters a cycle.

## Control Flow

The file is declarative: derive macros from `rustc_macros` generate diagnostic emission behavior from attributes. Runtime query code constructs these structs/enums, and the diagnostic framework formats spans, notes, help, and code labels.

## Dependencies

The file depends on `rustc_errors::codes::*`, `rustc_hir::limit::Limit`, `rustc_macros::{Diagnostic, Subdiagnostic}`, and `rustc_span::{Span, Symbol}`.

## Integration Points

Query execution and cycle handling code use these diagnostics when recursion depth overflows or dependency cycles are detected. The messages link to rustc dev guide query documentation.

## Risks

Diagnostic attribute strings and field names are part of macro-generated behavior; renaming fields without updating attributes breaks compilation. Cycle diagnostics depend on callers providing meaningful stack descriptions and spans.

## Test and Build Signals

Build verifies diagnostic macro attributes. UI tests for recursion-limit overflow, recursive type aliases, trait aliases, ordinary query cycles, cycle usage notes, and nested cycle ICE paths validate emitted diagnostics.
