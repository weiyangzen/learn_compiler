# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/inspect/build.rs

## Purpose

This file incrementally builds proof trees while trait solving runs. It records evaluation steps, nested probes, added goals, canonical response points, impl arguments, and final canonical states, then converts mutable work-in-progress structures into the immutable inspect data types exported by `rustc_type_ir`.

## Important APIs and Data Structures

- `ProofTreeBuilder<D>` owns optional proof-tree state. `Some` means build, `None` means noop.
- `EvaluationStepBuilder<D>` is carried by `EvalCtxt` while a canonical evaluation step runs.
- `WipEvaluationStep<I>` tracks canonical var values, nested probe depth, and the root `WipProbe`.
- `WipProbe<I>` stores initial variable count, ordered steps, probe kind, and final canonical state.
- `WipProbeStep<I>` records added goals, nested probes, canonical-response creation, and impl-arg recording.

## Control Flow

`ProofTreeBuilder::new` creates active state, while `new_noop` disables all recording. When a search-graph computation starts, `new_evaluation_step` captures initial canonical variable values and creates a root WIP probe. As the eval context runs, it adds new inference variables, nested probe scopes, added goals, recorded impl args, and canonical response markers.

Nested probe handling moves the builder state into a nested `EvaluationStepBuilder`, appends a `NestedProbe` step, increments depth, and later truncates variable values back to the nested probe's starting count when finishing the probe. Final states are canonicalized using all currently known var values and the max input universe. At the end of a root evaluation, `finish_evaluation_step` finalizes the WIP tree, and `unwrap` returns the completed root `inspect::Probe`.

## Dependencies

The file depends on `rustc_type_ir::solve::inspect` data types, canonical-state construction from `crate::canonical`, and `SolverDelegate` for canonicalization context. It is intentionally coupled to `EvalCtxt` events but keeps proof-tree data in inspect-owned forms.

## Integration Points

- `search_graph.rs` uses `ProofTreeBuilder` as its inspect builder type.
- `EvalCtxt::enter_canonical` starts and finishes evaluation steps.
- `probe.rs` uses `take_and_enter_probe`, `probe_kind`, `probe_final_state`, and `finish_probe` for candidate and nested probes.
- Candidate impl paths call `EvalCtxt::record_impl_args`, which records `RecordImplArgs` steps here.

## Risks

The builder relies on depth and last-step invariants. `current_evaluation_scope` panics if probe nesting is inconsistent. Finalization unwraps required `kind` and `final_state`, so every active probe must record both before completion. Variable truncation on `finish_probe` is necessary for canonical-state consistency; incorrect truncation could make proof-tree snapshots impossible to replay or inspect.

## Test and Build Signals

Proof-tree tests should verify nested probe structure, added-goal ordering, impl-arg recording, canonical response markers, and noop behavior. Build signals come from the exact conversion between WIP steps and `inspect::ProbeStep` variants.
