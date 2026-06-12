# Research: sources/rust/src/tools/miri/src/concurrency/data_race_handler.rs

## Purpose
This file defines the top-level dispatch enums for Miri data-race handling. It abstracts over disabled detection, GenMC model-checking mode, and the default vector-clock detector, both globally and per allocation.

## Important APIs/data structures
`GlobalDataRaceHandler` has variants `None`, `Genmc(Rc<GenmcCtx>)`, and `Vclocks(Box<data_race::GlobalState>)`. `AllocDataRaceHandler` has variants `None`, `Genmc`, and `Vclocks(data_race::AllocState, Option<weak_memory::AllocState>)`. Accessor methods expose typed references for vector-clock, weak-memory, or GenMC state.

## Control flow
The code is simple dispatch: `as_*` methods return `Some` for the matching variant, and provenance visitors delegate to the active implementation. Global GenMC state is behind `Rc` because it must persist across repeated GenMC executions, while vector-clock allocation state is stored directly with each allocation.

## Dependencies
The file depends on `data_race`, `weak_memory`, `GenmcCtx`, and Miri provenance visitor traits. It uses `Rc` for shared GenMC context ownership.

## Integration points
Machine state stores a `GlobalDataRaceHandler`, and allocation extras store an `AllocDataRaceHandler`. Most concurrency, memory, and atomic paths use these enums to choose no-op behavior, vector-clock validation, weak-memory buffering, or GenMC delegation.

## Risks
Accessor misuse can silently skip logic if the wrong variant is active. `AllocDataRaceHandler::Genmc` carries no per-allocation Rust state, so GenMC paths must avoid assuming vector-clock allocation metadata exists. Provenance visitation must include all state that can keep allocations alive; missing delegation can break GC.

## Test/build signals
Build coverage is broad because many interpreter paths pattern-match through these handlers. Behavioral tests should cover all three modes: no detector, vector-clock detector with weak-memory optional state, and GenMC-enabled builds.
