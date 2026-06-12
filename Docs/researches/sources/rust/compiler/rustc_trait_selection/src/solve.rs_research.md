# Research: sources/rust/compiler/rustc_trait_selection/src/solve.rs

## Purpose
This is the module root for the rustc integration layer around `rustc_next_trait_solver`. It reexports solver APIs, wires local adapters, and provides the query provider for proof-tree evaluation.

## Important APIs and Data Structures
- `pub use rustc_next_trait_solver::solve::*` exposes core next-solver types.
- Submodules: `delegate`, `fulfill`, `inspect`, `normalize`, and `select`.
- Reexports include `FulfillmentCtxt`, `NextSolverError`, normalization helpers, and `InferCtxtSelectExt`.
- `evaluate_root_goal_for_proof_tree_raw` is the query provider wrapper around `SolverDelegate::evaluate_root_goal_for_proof_tree_raw`.
- `provide` installs `evaluate_root_goal_for_proof_tree_raw` into `Providers`.

## Control Flow
At runtime this file only forwards provider calls. A `TyCtxt` query receives a canonical goal, constructs/uses the `SolverDelegate` raw proof-tree evaluator, and returns the proof-tree data. All substantive solving, fulfillment, normalization, and selection control flow lives in child modules.

## Dependencies
The file depends on `rustc_next_trait_solver::solve`, `rustc_middle::query::Providers`, `TyCtxt`, and the local `SolverDelegate`.

## Integration Points
Compiler query setup calls `solve::provide` during provider registration. Other modules import next-solver functionality through this root rather than directly referencing every child module. Proof-tree inspection and diagnostics depend on the provider registered here.

## Risks
Because this module is the public face of the next-solver integration, reexport changes can ripple broadly. Query provider mismatches would break proof-tree consumers and diagnostic analysis. The root is intentionally thin, so risks mostly come from wiring or visibility errors.

## Test and Build Signals
Successful compiler build verifies module wiring and provider signatures. Next-solver diagnostic tests and any proof-tree-dependent selection/fulfillment paths exercise the registered query provider.
