# Research: sources/rust/compiler/rustc_middle/src/query/stack.rs

## Purpose

This file defines the query stack frame representation used primarily for cycle diagnostics. A frame records where a query was requested and which query/key pair it represents.

## Important APIs/data structures

- `QueryStackFrame<'tcx>` contains a `Span` and a `TaggedQueryKey<'tcx>`.
- `TaggedQueryKey` is generated from the query catalog and can provide names, descriptions, and default spans.

## Control flow

The file itself has no behavior beyond the struct definition. Query execution and cycle handling build vectors of `QueryStackFrame` values, then diagnostic code can inspect the tagged key and span.

## Dependencies

It depends on `rustc_span::Span` and generated `crate::queries::TaggedQueryKey`.

## Integration points

`Cycle` in `query/plumbing.rs` stores an optional usage frame and a list of stack frames. `job.rs` passes `Cycle` through waiters when deadlock/cycle handling resumes a blocked query. Diagnostic formatting uses the tagged key information.

## Risks

The frame must remain cheap to clone/debug because it appears in cycle paths. If `TaggedQueryKey` changes shape, this struct changes with generated query metadata. Poor spans or tagged keys lead to confusing cycle diagnostics.

## Test/build signals

Query cycle tests and diagnostics snapshots are the main behavioral signals. Compilation catches generated `TaggedQueryKey` mismatches.
