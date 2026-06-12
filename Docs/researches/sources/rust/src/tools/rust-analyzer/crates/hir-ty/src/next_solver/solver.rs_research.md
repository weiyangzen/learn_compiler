# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/solver.rs

## Purpose
This file implements `SolverContext`, rust-analyzer's delegate for `rustc_next_trait_solver`. It teaches the generic solver how to create inference variables, instantiate canonical values, evaluate consts, fetch associated items, add opaque hidden-type bounds, and apply selected fast paths.

## Important APIs/Data Structures
- `Goal<'db, P>` aliases rustc solve goals over `DbInterner`.
- `SolverContext<'db>` is a transparent wrapper around `InferCtxt`.
- The `SolverDelegate` implementation defines the core integration contract.

## Control Flow
The delegate builds inference contexts from canonical inputs, creates fresh vars based on generic-arg kind, and instantiates canonical values through `CanonicalExt`. Associated item lookup scans impl items by name and falls back to default trait associated type/const bodies. Opaque hidden-type processing adds a well-formed goal and instantiated item-bound goals with matching opaque aliases replaced by the concrete hidden type. `compute_goal_fast_path` returns immediate certainty for common cases such as trivial sizedness, pure `Copy`/`Clone`, region outlives, type outlives, var-var subtype/coerce, trivial well-formedness, and dyn compatibility.

## Dependencies
The file depends on `rustc_next_trait_solver::delegate::SolverDelegate`, `rustc_type_ir::solve` types, HIR signatures, const-eval database APIs, `TypingMode`, `PredicateKind`, `ClauseKind`, `TyKind`, and `sizedness_fast_path`.

## Integration Points
This is the boundary between rust-analyzer inference data and the upstream solver algorithm. It is used by fulfillment and selection whenever the solver needs project-specific facts from HIR or the database.

## Risks
Several methods are intentionally incomplete: leak checking and well-formed goals are stubbed, region constraints are empty, and `is_transmutable` always returns `Yes`. Fast paths can affect inference and must remain conservative. Associated item fallback must match Rust semantics for defaults and erased typing modes.

## Test/Build Signals
Indirect tests cover this heavily through trait solving, associated type normalization, const-eval in types, dyn coercions, sizedness, and Copy/Clone behavior. Comments mention rustc issue references and FIXME markers that should guide regression coverage.
