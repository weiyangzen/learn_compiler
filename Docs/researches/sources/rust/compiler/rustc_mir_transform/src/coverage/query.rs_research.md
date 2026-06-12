# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/query.rs

## Purpose

`query.rs` registers and implements coverage-related compiler queries and hooks. It determines whether a local definition is eligible for coverage, resolves inherited `#[coverage]` attributes, and converts stored function coverage data into concrete coverage ID information after MIR optimizations.

## Important APIs and Data Structures

- `provide(providers)` installs `is_eligible_for_coverage`, `coverage_attr_on`, and `coverage_ids_info`.
- `is_eligible_for_coverage(tcx, def_id)` filters to fn-like, non-naked, coverage-on definitions.
- `coverage_attr_on(tcx, def_id)` recursively resolves explicit `#[coverage(on/off)]`, `#[automatically_derived]`, and parent defaults.
- `coverage_ids_info(tcx, instance_def)` returns `CoverageIdsInfo` with physical counters, terms, and expressions.
- `all_coverage_in_mir_body()` and `is_inlined()` scan non-inlined coverage statements in final MIR.

## Control Flow

Eligibility first rejects non-fn-like definitions, naked functions, and definitions where inherited coverage attributes resolve to off. ID generation loads instance MIR and its `function_coverage_info`, scans surviving virtual counters, marks BCBs referenced by code and branch mappings as needing counters, clones and repartitions the priority list so optimized-away nodes are later, builds node counters, transcribes them into physical counters/expressions, and returns `CoverageIdsInfo`.

## Dependencies

The file depends on HIR coverage attributes, codegen function attribute flags, `DenseBitSet`, MIR coverage types, `Body`, `StatementKind`, `ty::InstanceKind`, provider registration, and local counter helpers `make_node_counters` and `transcribe_counters`.

## Integration Points

`coverage/mod.rs` calls `tcx.is_eligible_for_coverage()` before instrumentation. Codegen or downstream coverage map generation calls `coverage_ids_info` to turn BCB terms into counter IDs. Attribute resolution affects nested items and closures because parent definitions are queried recursively.

## Risks

The final-MIR scan ignores inlined coverage statements, so incorrect source-scope inlining metadata can affect counter survival. Repartitioning the priority list is counterintuitive but required for skipped optimized-away counters; changing it can produce unstable or incorrect physical counter allocation. `#[automatically_derived]` is treated as implicit off and affects nested definitions, which may surprise coverage expectations.

## Test and Build Signals

Tests should cover explicit coverage attributes, inherited attributes, derived impls, naked functions, optimized-away counters, inlined functions, branch mappings needing two counters, and unreachable/sink priority behavior. Assertions around the synthetic sink node and `bcbs_seen` are direct signals for broken counter priority invariants.
