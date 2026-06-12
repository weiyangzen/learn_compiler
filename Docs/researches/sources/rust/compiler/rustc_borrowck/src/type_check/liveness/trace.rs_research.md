# Research: sources/rust/compiler/rustc_borrowck/src/type_check/liveness/trace.rs

## Purpose

This file implements the flow-sensitive portion of type liveness for borrow checking. For each relevant MIR local, it traces backwards from ordinary uses to compute use-liveness, traces backwards from effective drops to compute drop-liveness, and turns those point sets into region liveness constraints. It also runs drop-check analysis so drop-liveness respects destructor requirements and `#[may_dangle]`.

## Important APIs and Data Structures

- `trace` is the entry point from `liveness::generate`.
- `LivenessContext` holds the mutable `TypeChecker`, `DenseLocationMap`, `MoveData`, local use/def/drop index, cached dropck results, and lazily computed `MaybeInitializedPlaces`.
- `LivenessResults` owns per-local state: definition points, `use_live_at`, `drop_live_at`, drop locations, and a DFS stack.
- `DropData` caches `DropckOutlivesResult` plus optional query region constraints for a dropped type.
- `compute_use_live_points_for` performs a reverse CFG walk from uses to definitions.
- `compute_drop_live_points_for` and `compute_drop_live_points_for_block` perform reverse drop-liveness walks from initialized drops until definitions or use-live points.
- `add_use_live_facts_for`, `add_drop_live_facts_for`, and `make_all_regions_live` translate point sets and dropck kinds into `LivenessValues` entries and Polonius drop facts.

## Control Flow

`trace` builds a `LocalUseMap`, constructs a `LivenessContext`, initializes `LivenessResults`, adds extra Polonius drop facts for non-relevant locals with free regions, computes liveness for all relevant locals, and runs dropck for boring locals to force overflow detection.

For each relevant local, the algorithm clears per-local state, records definition points, walks backwards from ordinary uses, then considers drop terminators for which the local or one of its descendants is maybe initialized. Drop-liveness uses the `MaybeInitializedPlaces` dataflow cursor lazily and only when a relevant local has drop points. After point sets are computed, use-live points make every free region in the local type live; drop-live points only make regions required by `dropck_outlives` live and also emit legacy Polonius drop facts.

## Dependencies

The file depends on MIR dataflow (`MaybeInitializedPlaces`, `Analysis`, `ResultsCursor`), move path metadata (`MoveData`, `MovePathIndex`), point/location mapping (`DenseLocationMap`, `PointIndex`), interval and bit sets, dropck trait queries, and `TypeChecker` helpers for pushing region constraints. It uses `for_liveness::FreeRegionsVisitor` to enumerate regions in types and the legacy Polonius fact emitter for drop facts.

## Integration Points

This module writes into `typeck.constraints.liveness_constraints`, `typeck.constraints.outlives_constraints` through `push_region_constraints`, and optional Polonius facts/context. It receives its relevant/boring local partition from `liveness/mod.rs` and depends on `LocalUseMap` to provide the precise use, def, and drop points. The returned data is implicit: it mutates the borrow-check type-checker state consumed by later region inference.

## Risks

The reverse CFG algorithms are sensitive to point ordering, terminator locations, and whether ranges are inclusive or exclusive. Drop-liveness is especially subtle because it must stop at definitions or use-live points, only start from drops that can actually run, and account for partial initialization through move-path descendants. The lazy `MaybeInitializedPlaces` fast path avoids cost on common cases but still computes all move paths once triggered. Dropck query failures are handled by a diagnostic probe and default drop data, so error paths must avoid contaminating the main inference context.

## Test and Build Signals

Expected coverage comes from compiler UI tests for NLL liveness, drop order, partial moves, destructor lifetime requirements, `#[may_dangle]`, dropck overflow reporting, and Polonius facts. Performance signals should include large MIR bodies with many move paths because the lazy initialization dataflow is explicitly performance-motivated. There are no direct unit tests in this file.
