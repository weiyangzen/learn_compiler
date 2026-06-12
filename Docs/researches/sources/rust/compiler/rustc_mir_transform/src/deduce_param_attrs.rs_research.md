# Research: sources/rust/compiler/rustc_mir_transform/src/deduce_param_attrs.rs

## Purpose

`deduce_param_attrs.rs` computes supplementary parameter usage attributes from optimized MIR for metadata and downstream optimization. It summarizes whether the return place and arguments are mutated, captured, dropped, or shared-borrowed.

## Important APIs and Data Structures

- `deduced_param_attrs(tcx, def_id)` returns an arena-allocated slice of `DeducedParamAttrs`.
- `DeduceParamAttrs` is a MIR visitor with an `IndexVec<Local, UsageSummary>`.
- `type_will_always_be_passed_directly(ty)` is a fast-path filter for scalar/direct types.
- `UsageSummary` flags include mutation, capture, drop, and shared borrow semantics.

## Control Flow

The query exits early when not optimizing, in incremental mode, without the `Freeze` lang item, when all parameters are direct ABI types, when MIR is unavailable, or when spread args are present. It visits optimized MIR, marking return place as mutated initially, then updates usage based on place contexts. Indirect first projections are ignored for parameter-local mutation. Drops of whole parameters set `DROP`, mutating/capturing contexts set both flags as appropriate, shared borrows set shared borrow and capture, raw borrows conservatively set mutate and capture, and call moves of parameters mark mutate/capture because indirect ABI passing may write through the callee copy. Tail calls conservatively mark all parameters mutate/capture. Trailing default entries are trimmed before returning.

## Dependencies

The file depends on MIR visitor place contexts, `LocalDecls`, `TyCtxt`, `LocalDefId`, `DeducedParamAttrs`, `UsageSummary`, type signatures, lang items, and optimization/incremental session options.

## Integration Points

The result is stored in crate metadata so dependent crates can use parameter attributes. It relies on no further MIR-level transformations after `optimized_mir`, because the observed local mutation behavior is not guaranteed to be preserved by later transforms. Codegen consumers can use this best-effort information for readonly/writable-style optimizations.

## Risks

The analysis is deliberately conservative around raw borrows, call moves, tail calls, spread args, and missing `Freeze`. Running more MIR transforms after the query would invalidate its conclusions. Incorrectly classifying an argument as not mutated can be unsound for indirect ABI passing. The direct-type fast path must match backend ABI realities well enough to avoid wasted work without skipping useful cases.

## Test and Build Signals

Tests should cover direct scalar parameters, indirect aggregate parameters, moves into calls, tail calls, shared/raw borrows, drops, return place behavior, spread args, optimization-level gating, incremental-mode skip, and metadata availability to downstream crates. Trace output includes the computed usage vector.
