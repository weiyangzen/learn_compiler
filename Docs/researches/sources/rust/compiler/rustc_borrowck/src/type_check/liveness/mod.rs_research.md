# Research: sources/rust/compiler/rustc_borrowck/src/type_check/liveness/mod.rs

## Purpose

This file coordinates MIR borrow-check liveness generation for region inference. It combines a local-selection fast path, flow-sensitive liveness tracing, and direct recording of regions appearing in rvalues/calls so that `MirTypeckRegionConstraints.liveness_constraints` records which region variables must be live at which MIR locations.

## Important APIs and Data Structures

- `generate` is the entry point called by MIR type checking after type constraints have been collected and before region inference consumes them.
- `compute_relevant_live_locals` partitions MIR locals into locals needing flow-sensitive liveness and "boring" locals whose regions already outlive free regions.
- `regions_that_outlive_free_regions` computes the closure of universal/free regions over the reverse outlives graph.
- `record_regular_live_regions` scans the body for regions embedded directly in CFG-local type positions such as rvalues, generic args, regions, and call-related types.
- `LiveVariablesVisitor` is a MIR visitor that records free regions in `GenericArgsRef`, `Region`, and `Ty` values at their concrete `Location`.

## Control Flow

`generate` first computes regions already known to outlive free regions from the current outlives constraints. In Polonius-next mode it records boring NLL locals in the `PoloniusContext` and then broadens `free_regions` to every universal region because Polonius' flow-sensitive model cannot use the same location-insensitive shortcut as classic NLL.

Next, it computes relevant and boring locals, invokes `trace::trace` to produce use-live and drop-live facts for relevant locals, and finally runs `record_regular_live_regions` over all basic blocks. The visitor records regions at specific CFG locations and rejects visits to return/yield/resume/user/local declaration type contexts because those are outside CFG locations and should not be processed by this visitor.

## Dependencies

The file depends on MIR visitor APIs, `DenseLocationMap`, `MoveData`, `LivenessValues`, `OutlivesConstraintSet`, `UniversalRegions`, and `PoloniusContext`. It also depends on `itertools::partition_map` and `FxHashSet` for local partitioning and region reachability. The sibling `trace` module performs the heavy flow-sensitive traversal, while `local_use_map` is declared here and used by `trace.rs`.

## Integration Points

The main integration point is `type_check::type_check`, which calls `liveness::generate` after MIR type checking and signature checks. The generated liveness facts are later consumed by region inference. Polonius integration is explicit: boring locals and live-region variance are recorded when `-Zpolonius=next` is enabled, and the classic liveness shortcut is adjusted for Polonius semantics.

## Risks

The distinction between relevant and boring locals is subtle and depends on outlives constraints already collected before liveness generation. If new constraints are added later or if Polonius behavior diverges, locals could be incorrectly skipped or over-approximated. `LiveVariablesVisitor` assumes it only sees CFG-located type contexts; encountering declaration/signature contexts triggers `span_bug!`. Region recording also relies on `for_each_free_region` and `as_var`, so unexpected placeholders or error regions must already be handled elsewhere.

## Test and Build Signals

Build coverage comes from compiling `rustc_borrowck` and the broader compiler. Behavioral signals are borrow-check and NLL tests involving liveness, drops, calls, rvalues, and Polonius-next diagnostics. There are no local unit tests in this file; regressions are most likely caught by UI tests for lifetime errors, drop-check behavior, and Polonius fact generation.
