# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/format_proof_tree.rs

## Purpose
This file serializes next-solver proof trees into structured, serde-compatible data. It is diagnostic/support code for inspecting goal evaluation, candidates, nested goals, and impl headers.

## Important APIs and Data Structures
- `ProofTreeData` records a formatted goal, result, depth, and candidate list.
- `CandidateData` records candidate kind, result, optional impl header, and nested proof-tree data.
- `dump_proof_tree_structured` is the public entry point that wraps a `GoalEvaluation` in `InspectGoal` and serializes it.
- `ProofTreeSerializer` recursively serializes goals and candidates.

## Control Flow
The entry point creates an `InspectGoal` at depth zero with `GoalSource::Misc`. `serialize_goal` maps each inspected candidate into `CandidateData`. `serialize_candidate` probes the inference context before instantiating nested goals, preventing nested proof-tree exploration from committing inference side effects. `get_impl_header` extracts source text for ordinary impl candidates and reconstructs a derive-like header for builtin derive impls.

## Dependencies
This file depends on `rustc_type_ir::solve::inspect`, local `inspect::{InspectGoal, InspectCandidate}`, `InferCtxt`, `AnyImplId`, `Span`, serde derives, and `hir_def` source lookup utilities.

## Integration Points
`fulfill.rs` calls inspection hooks after root-goal evaluation, and external diagnostics or tooling can consume the serialized `ProofTreeData`. The impl-header extraction integrates solver candidates with rust-analyzer's source database.

## Risks
The output is debug-string based, so it is useful for inspection but not a stable semantic format. Source extraction can be expensive or fragile if candidate ids lack source mappings. The derive header uses string formatting and may not exactly match original source syntax.

## Test and Build Signals
Build errors will occur if rustc proof-tree inspection APIs change. Runtime validation should focus on proof tree dumps for ordinary impls, builtin derives, candidates with nested goals, and ensuring probes keep serialization side-effect-free.
