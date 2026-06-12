# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/mod.rs

## Purpose

`coverage/mod.rs` defines the `InstrumentCoverage` MIR pass and the top-level orchestration for function coverage instrumentation. It decides eligibility, extracts HIR and MIR mapping data, prepares counter data, injects virtual counter statements, and stores `FunctionCoverageInfo` on the MIR body.

## Important APIs and Data Structures

- `InstrumentCoverage` implements `crate::MirPass`.
- `instrument_function_for_coverage(tcx, mir_body)` performs the pass body.
- `inject_coverage_statements()` inserts one `CoverageKind::VirtualCounter { bcb }` statement at each BCB leader block.
- `inject_statement()` creates a `StatementKind::Coverage` using the target block terminator's `SourceInfo`.
- Submodules include `counters`, `expansion`, `from_mir`, `graph`, `hir_info`, `mappings`, `query`, `spans`, and tests.

## Control Flow

The pass is enabled only when the session requests coverage. It asserts it is not running on promoted MIR, checks local coverage eligibility, skips functions whose start block is unreachable, then instruments. Instrumentation extracts HIR info, builds `CoverageGraph`, extracts mappings, prepares BCB counter data, injects virtual counters, and writes `FunctionCoverageInfo` with source hash, node flow data, priority list, and mappings. If mapping extraction fails, it logs and leaves the function uninstrumented.

## Dependencies

The module uses MIR statement and terminator types, `CoverageKind`, `FunctionCoverageInfo`, `TyCtxt`, tracing, the local graph/mapping/counter modules, and eligibility hooks provided in `coverage/query.rs`.

## Integration Points

This pass sits in the MIR transform pipeline after promotion and before later optimization/codegen. The virtual counters survive into final MIR, where `coverage/query.rs` derives concrete counter IDs. `FunctionCoverageInfo` becomes the shared data structure connecting MIR instrumentation to codegen coverage maps.

## Risks

The pass assumes no promoted MIR reaches it and that virtual counters are inserted before later MIR optimizations. If mappings are empty, all coverage for a function is skipped even if counters could be inserted. Injecting counters at BCB leaders relies on BCB leaders surviving or being traceable later. The unreachable-start-block skip avoids invalid instrumentation but may hide coverage for pathological MIR bodies.

## Test and Build Signals

Coverage-enabled compiler tests should show `FunctionCoverageInfo` only for eligible, reachable functions. MIR dumps should contain leading virtual coverage statements on BCB leader blocks. Query tests should confirm later counter ID generation still sees surviving counters after optimization. Debug logs identify functions skipped due to ineligibility, unreachable starts, or mapping extraction failure.
