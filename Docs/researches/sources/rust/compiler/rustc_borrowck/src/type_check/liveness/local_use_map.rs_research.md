# Research: sources/rust/compiler/rustc_borrowck/src/type_check/liveness/local_use_map.rs

## Purpose

`local_use_map.rs` builds a per-local index of MIR locations where selected locals are defined, used, or dropped. Liveness computation uses this sparse cross-reference to efficiently iterate relevant appearances for locals being analyzed.

## Important APIs and Data Structures

- `LocalUseMap` stores `first_def_at`, `first_use_at`, `first_drop_at`, and a shared `appearances` arena.
- `Appearance` records a `PointIndex` and a linked-list `next` pointer.
- `AppearanceIndex` indexes the `appearances` `IndexVec`.
- `LocalUseMap::build()` constructs the map for a supplied `live_locals` slice.
- `defs()`, `uses()`, and `drops()` return point iterators for one local.
- `LocalUseMapBuild` is the MIR visitor that populates the linked lists.

## Control Flow

Construction allocates `IndexVec`s matching all body locals but only records data for locals listed in `live_locals`. It creates a boolean lookup vector for constant-time membership checks, then visits the MIR body.

During `visit_local`, the visitor checks whether the local is tracked and asks `def_use::categorize` to classify the `PlaceContext` as a definition, use, or drop. It maps the MIR `Location` to a dense `PointIndex`, pushes a new `Appearance`, and links it at the head of the matching per-local list. Query iterators follow `next` pointers from the selected head and map each appearance to its point.

## Dependencies

This file depends on MIR visitor infrastructure, `PlaceContext`, `Body`, `Local`, `Location`, `DenseLocationMap`, `PointIndex`, `IndexVec`, and crate-local `def_use::categorize`/`DefUse`.

## Integration Points

The liveness analysis under `type_check/liveness` uses `LocalUseMap` to find where live locals are assigned, read/modified, or dropped, which feeds region liveness constraints in `LivenessValues`. The dense point mapping aligns these appearances with dataflow and region-inference point sets.

## Risks

The map intentionally uses full-size `IndexVec`s for speed and sparse population; consumers must only expect meaningful lists for tracked locals. Because new appearances are pushed at the head, iteration order is reverse visitation order unless later consumers reorder or do not rely on order. Correctness depends on `def_use::categorize` matching borrowck's definition/use/drop semantics, especially excluding `DROP(x)` from normal uses.

## Test and Build Signals

Signals include liveness tests for assignments, reads, mutations, drops, and locals excluded from analysis. Build signals include visitor compatibility with MIR changes and correct conversion from locations to dense points. Runtime regressions usually appear as missing or extra liveness points and therefore lifetime errors that are too weak or too strong.
