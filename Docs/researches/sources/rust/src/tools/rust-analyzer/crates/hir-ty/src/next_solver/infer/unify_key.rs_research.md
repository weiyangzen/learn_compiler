# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/unify_key.rs

## Purpose

This file defines unification keys and values for region and const inference variables. It specifies how unknown and known region/const variables merge in `ena` union tables, including universe and span handling.

## Important APIs and Data Structures

- `RegionVariableValue<'db>` is `Known { value, span }` or `Unknown { universe, span }`.
- `RegionVidKey<'db>` wraps `RegionVid` for the region unification table.
- `RegionUnificationError` reports invalid region unification.
- `ConstVariableValue<'db>` is `Known { value }` or `Unknown { span, universe }`.
- `ConstVidKey<'db>` wraps `ConstVid` for the const unification table.
- `ConstVariableValue::known` extracts known const values.

## Control Flow

`RegionVidKey` and `ConstVidKey` implement `UnifyKey` by mapping solver variable IDs to table indices. Region value unification rejects known/known merges, merges known/unknown only when the unknown variable's universe can name the known region's universe, and merges unknown/unknown by taking the minimum universe and best span. Const value unification panics on known/known, keeps the known value for known/unknown, and merges unknown/unknown with minimum universe and best span.

## Dependencies

The file depends on `ena::unify`, `rustc_type_ir` region/const IDs and universe indices, local `Region`, `Const`, and `Span`.

## Integration Points

Region constraint storage uses `RegionVidKey` for opportunistic equality resolution and rollback-aware unification. Const inference uses `ConstVidKey` in `InferCtxtInner` and generalization. Snapshot/fudge logic probes `ConstVariableValue` for spans and known states.

## Risks

Region known/unknown unification is soundness-sensitive because it allows only universal regions nameable by the unknown's universe; `ReVar` or `ReBound` known values panic. Known/known merges must be avoided by callers. Span selection affects diagnostics but not semantics. Universe minimum logic must stay aligned with type-variable behavior.

## Test and Build Signals

Signals include successful unknown/unknown merges with minimum universe, rejection of non-nameable region known values, preservation of known const values when merging with unknowns, and panics or errors when callers attempt invalid known/known unification paths.
