# Research: sources/rust/compiler/rustc_mir_transform/src/impossible_predicates.rs

## Purpose
`impossible_predicates.rs` implements a required MIR pass that detects bodies whose global where-clauses cannot be satisfied and replaces such bodies with a single unreachable block. This prevents optimization and evaluation from reasoning inside code that is only type-correct because of features such as trivial bounds but can never be called under valid assumptions.

## Important APIs and Data Structures
- `ImpossiblePredicates` implements `MirPass`.
- `has_impossible_predicates(tcx, def_id)` instantiates predicates, filters problematic generic/local/const-projection predicates, elaborates trait predicates, and calls `traits::impossible_predicates`.
- `TypeFlags::HAS_FREE_LOCAL_NAMES` and `TypeFlags::HAS_CT_PROJECTION` are used to skip predicates that cannot be globally evaluated or may cause cycles.
- The body rewrite touches `basic_blocks`, `START_BLOCK`, `var_debug_info`, and `local_decls`.

## Control Flow
`run_pass` checks whether the body is already tainted by errors or has impossible predicates. If so, it truncates the CFG to the start block, clears statements, replaces the terminator with `Unreachable`, clears debug info, and truncates locals down to return place plus arguments.

## Dependencies
The pass depends on `rustc_trait_selection::traits` for predicate elaboration and impossibility checking, MIR body mutation APIs, type visitation flags, and `TyCtxt::predicates_of`. It imports `Unnormalized::skip_norm_wip` because it intentionally avoids normalization for filtered predicates.

## Integration Points
This pass protects downstream MIR optimizations from evaluating bodies with unsatisfiable assumptions. It is required and can run before passes that rely on trait predicates or body layout. It leaves a syntactically simple unreachable body that later passes and codegen can handle.

## Risks
The main risks are false positives that erase reachable code, false negatives that allow impossible bodies into optimizations, and query cycles from normalizing generic or const-projection predicates. The explicit filtering of local names and const projections is the core cycle-avoidance mechanism.

## Test and Build Signals
Tests should cover `trivial_bounds`, impossible global clauses like `String: Copy`, generic clauses that must be skipped, const-projection predicates, and bodies tainted by errors. MIR shape after the pass should be one start block with an `Unreachable` terminator and no extra locals beyond return and arguments.
