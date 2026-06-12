# Research: sources/rust/src/tools/miri/src/borrow_tracker/stacked_borrows/diagnostics.rs

## Purpose

This module records and reports diagnostic history for Stacked Borrows violations. It turns retag, access, deallocation, invalidation, and protector events into user-facing error messages with relevant spans.

## Important APIs/Data Structures

- `AllocHistory` stores root item/span plus creation, invalidation, and protector events for one allocation.
- `Creation`, `Invalidation`, `InvalidationCause`, and `Protection` model recorded history entries.
- `TagHistory` packages created/invalidated/protected span data for diagnostics.
- `DiagnosticCxBuilder` creates operation-specific diagnostic contexts for retag, read, write, and deallocation.
- `DiagnosticCx` records operation context, allocation history, machine reference, and current offset.
- `RetagInfo` and `RetagCause` summarize why a retag happened.

## Control Flow

Borrow-stack operations build a diagnostic context, log creation/invalidation/protector events as the operation proceeds, and call fatal error helpers when an access, grant, protector, or deallocation violation is detected. `get_logs_relevant_to` searches recent creation events by tag and offset, falls back to any creation for the tag, then root-tag creation, and pairs that with latest invalidation/protector information. Error methods format the attempted action, compute the stack-based cause, attach operation summaries, and emit `StackedBorrowsUb`.

## Dependencies

The module depends on Stacked Borrows types such as `Stack`, `Item`, `Permission`, `ProvenanceExtra`, `RetagOp` context, shared borrow tracker types, Miri diagnostics (`TerminationInfo`, `NonHaltingDiagnostic`), `rustc_span`, `rustc_abi::Size`, `FxHashSet`, and `SmallVec`.

## Integration Points

Stacked Borrows allocation state uses this module when retagging and checking reads/writes/deallocations. The global tracked pointer tag set can emit non-halting diagnostics when tracked tags are popped. Final errors surface through Miri's machine-stop termination path.

## Risks

Diagnostic quality depends on recording the right span at the right time; function-entry retags intentionally use the caller span for invalidations. Zero-size retags create special messages because no actual tag exists in memory. History retention must track live tags to avoid unbounded growth while keeping enough context for useful errors.

## Test/Build Signals

Signals include Stacked Borrows UI tests that compare error messages and spans, tracked-pointer diagnostics tests, protector violation tests, and zero-sized retag/access cases.
