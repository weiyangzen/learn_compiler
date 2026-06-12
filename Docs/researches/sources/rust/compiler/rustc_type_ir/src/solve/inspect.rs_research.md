# Research: sources/rust/compiler/rustc_type_ir/src/solve/inspect.rs

## Purpose

This file defines the data structures used to inspect trait solver behavior through shallow proof trees. The structures canonicalize solver-local state so diagnostics and codegen selection can replay or inspect solver decisions without leaking inference variables from nested inference contexts.

## Important APIs/data structures

- `State<I, T>` stores canonical variable values plus arbitrary data.
- `CanonicalState<I, T>` aliases `Canonical<I, State<I, T>>`.
- `GoalEvaluation<I>` records the uncanonicalized root goal, original canonical values, final probe revision, and query result.
- `Probe<I>` represents a self-contained solver computation or probe, with chronological steps, kind, and final canonical state.
- `ProbeStep<I>` records added goals, nested probes, impl argument recording, and canonical response construction.
- `ProbeKind<I>` identifies root evaluations and specific probe contexts such as trait candidates, normalized self-type assembly, unsize assembly, projection compatibility, opaque storage lookup, and rigid alias checking.

## Control flow

The file itself is declarative. During solving, evaluation code builds `Probe` values as it enters probes, adds nested goals, records impl args, and makes canonical responses. Proof trees are shallow: nested goals are not recursively materialized in place; visitors can recompute nested goals in the parent inference context as needed.

## Dependencies

The file depends on `Canonical`, `CanonicalVarValues`, `Interner`, `Goal`, `GoalSource`, `CandidateSource`, `Certainty`, and `QueryResult`. It uses derive macros for type visiting and folding so proof-tree data can participate in canonicalization and traversal.

## Integration points

Trait solver diagnostics and codegen selection consume these proof-tree records. `search_graph::Delegate` has proof-tree hooks, and `SearchGraph::evaluate_root_goal_for_proof_tree` uses the delegate's proof-tree builder to evaluate an inspectable root.

## Risks

The main risk is leaking solver-local inference variables if data stored in proof trees is not canonicalized as `CanonicalState`. Because proof trees are shallow, users must understand that visiting nested goals recomputes them and may observe parent-context behavior rather than a fully materialized tree. Missing `ProbeKind` distinctions can reduce diagnostics precision.

## Test/build signals

Diagnostics tests that inspect solver candidates, impl selection, projection compatibility, and opaque type behavior are relevant. Build signals include successful derives for folding/visiting and stable hashing of the structures through query result paths.
