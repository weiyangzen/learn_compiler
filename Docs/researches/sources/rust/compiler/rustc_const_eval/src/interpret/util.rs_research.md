# Research: sources/rust/compiler/rustc_const_eval/src/interpret/util.rs

## Purpose

`interpret/util.rs` contains small but central interpreter helpers for dyn-trait obligation checks, monomorphization guards, static allocation setup, result extraction for const allocations, and tracing-span entry.

## Important APIs/Data Structures

- `type_implements_dyn_trait` evaluates whether a concrete type satisfies a `dyn Trait` predicate list under the interpreter typing environment.
- `ensure_monomorphic_enough` rejects types containing generic parameters with `TooGeneric`.
- `InterpretationResult for ConstAllocation` removes the allocation from interpreter memory and interns it into `TyCtxt`.
- `create_static_alloc` creates the mutable interpreter allocation backing a static initializer and records static root IDs.
- `EnteredTraceSpan` and `enter_trace_span!` abstract over enabled/disabled tracing.

## Control Flow

`type_implements_dyn_trait` first checks both input types for generic parameters, extracts the dynamic predicates, creates an inference context from `ecx.typing_env`, registers obligations with the candidate type substituted as `Self`, promotes erased regions to `'static`, then combines obligation and region-resolution success. Static allocation creation mirrors the global static allocation's size and alignment, reserves the allocation ID, records the root, inserts uninitialized stack memory, and returns a place for evaluation.

## Dependencies

The helper uses `rustc_infer` and `rustc_trait_selection` for obligation evaluation, `rustc_middle` MIR allocation primitives, interpreter memory kinds and places, and `CompileTimeMachine`/`CompileTimeInterpCx` from `const_eval`.

## Integration Points

It is part of the shared interpreter utility surface used by casts, trait-object operations, static evaluation, const allocation production, and tracing-heavy interpreter execution paths.

## Risks

Obligation evaluation treats ambiguity as failure, which is appropriate for runtime checks but can reject underconstrained situations. `create_static_alloc` asserts size/alignment consistency with `GlobalAlloc::Static`; layout or static-allocation contract drift will become hard assertions. `ConstAllocation::make_result` assumes the place provenance has an allocation ID still present in the allocation map.

## Test/Build Signals

Signals include successful `rustc_const_eval` builds, const/static initializer tests, dyn-trait cast tests, and trace-enabled Miri runs using `enter_trace_span!`. Failures tend to surface as `TooGeneric`, assertion failures during static allocation, or trait obligation mismatches.
