# Research: sources/rust/compiler/rustc_mir_transform/src/cross_crate_inline.rs

## Purpose

`cross_crate_inline.rs` implements the `cross_crate_inlinable` provider. It decides whether optimized MIR for a local item should be made available for cross-crate inlining, balancing annotation semantics, optimization settings, MIR availability, and a small leaf-function cost model.

## Important APIs and Data Structures

- `provide(providers)` registers `cross_crate_inlinable`.
- `cross_crate_inlinable(tcx, def_id)` is the query implementation.
- `CostChecker` is a MIR visitor that counts calls, statements, landing pads, and unwind resumes.
- The logic uses `InlineAttr`, `DefKind`, `InliningThreshold`, `OptLevel`, and MIR pass manager decisions.

## Control Flow

The query rejects extern-indicator functions and non-function-like definitions, while constructors, closures, and synthetic coroutine bodies are immediately inlinable. It honors global threshold `Always`, intrinsic fallback bodies, source inline attributes, the mostly-unused hint, special f16/f128 argument/output cases, incremental compilation, optimization level, MIR availability, and threshold `Never/Sometimes`. For threshold-based decisions it visits optimized MIR and accepts only leaf-like bodies with no counted calls/resumes/landing pads and statements within the threshold.

## Dependencies

The file depends on HIR attributes and definition kinds, MIR visitor APIs, `TyCtxt`, query providers, session codegen options, MIR inliner pass decisions, and `inline::ForceInline`.

## Integration Points

The provider feeds metadata/codegen decisions for dependent crates. It mirrors `Instance::requires_inline` for early cases and coordinates with the MIR inliner by checking whether inline MIR will run. The cost model reads `tcx.optimized_mir(def_id)`, so it depends on the optimized MIR query pipeline.

## Risks

The function intentionally mixes semantic requirements and heuristic choices. Counting calls too broadly can reduce optimization, while too narrowly can grow downstream CGUs and compile time. Drop terminators are counted as calls only for non-trivially-pure clone/copy types, so type classification matters. Incremental mode intentionally disables inference to avoid extra rebuild work. Runtime MIR should not contain false unwind/edge, yield, or coroutine drop; encountering them is a compiler bug.

## Test and Build Signals

Signals include metadata tests for inline attributes, intrinsics, constructors/closures, incremental builds, f16/f128 signatures, and threshold changes. MIR visitor assertions should catch invalid runtime terminators. Compile-time and CGU-size benchmarks are relevant because the threshold exists to limit cross-crate code growth.
