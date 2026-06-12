# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/find_all_local_uses.rs

## Purpose

This file provides a small deterministic MIR visitor that finds every occurrence of a given `Local` in a MIR `Body`. It is diagnostic infrastructure: callers can ask where a local is mentioned, including both reads and writes, and receive a stable set of `Location`s.

## Important APIs/Data Structures

- `find(body: &Body<'_>, local: Local) -> BTreeSet<Location>` is the only public-in-module entry point.
- `AllLocalUsesVisitor` stores the target `Local` and the accumulated `BTreeSet<Location>`.
- The visitor implements `rustc_middle::mir::visit::Visitor` and overrides `visit_local`.
- `BTreeSet` is intentionally used instead of a hash set so output ordering is deterministic.

## Control Flow

`find` constructs `AllLocalUsesVisitor` with an empty set and calls `visit_body`. The MIR visitor framework walks the entire body. Every time `visit_local` sees a local equal to the requested target, it inserts the current MIR `Location` into the set. After traversal, `find` returns the set.

The visitor ignores `PlaceContext`; this means it treats assignments, reads, borrows, drops, and other local mentions uniformly. Multiple mentions at the same statement or terminator location collapse into one entry because the output is a set.

## Dependencies

The file depends only on standard `BTreeSet` and MIR visitor/types from `rustc_middle::mir`: `Body`, `Local`, `Location`, `PlaceContext`, and `Visitor`.

## Integration Points

The module is declared privately by `diagnostics/mod.rs` as `mod find_all_local_uses;`. Its intended consumers are sibling diagnostics that need a complete set of MIR locations for a local, usually to decide where to attach labels or whether a binding has later uses.

Because the API is `pub(super)`, it is scoped to the parent diagnostics module and not exported outside borrow-check diagnostics.

## Risks

The helper deliberately over-approximates "uses" by including all local occurrences regardless of context. Callers that need read-only or drop-specific classification must use another analysis or filter results themselves.

Locations are statement/terminator positions, not precise operand spans. A statement with multiple occurrences of the same local still yields one location. This is appropriate for deterministic diagnostics but not for fine-grained dataflow semantics.

## Test/Build Signals

Direct unit tests are unlikely for this tiny visitor. Coverage would come indirectly through diagnostics whose output depends on finding all local mentions. Relevant build signals are compiler checks for MIR visitor API changes. Behavioral signals are stable diagnostic ordering in borrow-check UI tests.
