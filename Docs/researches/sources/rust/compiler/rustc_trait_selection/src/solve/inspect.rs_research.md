# Research: sources/rust/compiler/rustc_trait_selection/src/solve/inspect.rs

## Purpose
This file is the public inspection module root for next-solver proof trees. It reexports the generic inspection types from `rustc_next_trait_solver` and the rustc-specific analysis helpers from its `analyse` child module.

## Important APIs and Data Structures
- `pub use rustc_next_trait_solver::solve::inspect::*` exposes low-level proof tree structures such as probes and probe steps.
- `mod analyse` contains rustc-specific wrappers and visitor APIs.
- `pub use analyse::*` exposes `InspectGoal`, `InspectCandidate`, `ProofTreeVisitor`, and `InferCtxtProofTreeExt`.

## Control Flow
There is no substantive runtime control flow in this module root. It exists to combine generic proof-tree data structures with the local analysis layer under one import path.

## Dependencies
The module depends on `rustc_next_trait_solver::solve::inspect` and the local `solve/inspect/analyse.rs` implementation.

## Integration Points
Selection and fulfillment diagnostics import `crate::solve::inspect` to inspect candidates and nested goals. The root keeps callers independent from whether a type is from the generic solver crate or the rustc analysis wrapper.

## Risks
Risks are limited to visibility and reexport churn. Removing or renaming exports here can break selection, fulfillment error derivation, and any external proof-tree consumers.

## Test and Build Signals
Compiler build is the main signal for this module root. Behavioral coverage comes indirectly through proof-tree users in `solve/select.rs` and `solve/fulfill/derive_errors.rs`.
