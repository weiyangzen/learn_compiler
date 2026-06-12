# Research: sources/rust/compiler/rustc_borrowck/src/constraints/mod.rs

## Purpose
This file defines storage for NLL outlives constraints and the index types used by region inference. It is the base data model consumed by graph construction and diagnostics.

## Important APIs/Data Structures
- `OutlivesConstraintSet<'tcx>` stores `OutlivesConstraint` values in an `IndexVec`.
- `OutlivesConstraint<'tcx>` records `sup`, `sub`, `locations`, `span`, `category`, variance diagnostic information, and whether it came from closure requirements.
- `OutlivesConstraintIndex` identifies constraints.
- `ConstraintSccIndex` identifies SCCs in the constraint graph.
- The `graph` submodule provides normal and reverse graph views.

## Control Flow
`OutlivesConstraintSet::push` logs the constraint, drops trivial self-constraints where `sup == sub`, and appends all other constraints. `graph` and `reverse_graph` pass the current constraint set and region count to `ConstraintGraph::new`. Indexing allows direct lookup by `OutlivesConstraintIndex`.

## Dependencies
The file depends on indexed vector utilities, MIR `ConstraintCategory`, region variables and type context, spans, variance diagnostic info, tracing, and `Locations` from borrowck type checking.

## Integration Points
MIR type checking and region inference produce constraints into this set. `constraints/graph.rs` reads the set for SCC computation and traversal. Diagnostics use the stored span, category, variance, and closure-origin fields to explain lifetime errors.

## Risks
Ignoring self-constraints is valid for inference but can hide provenance if future diagnostics need them. The comment notes field ordering is used for debug sorting convenience, so seemingly cosmetic reordering can affect logs. Graph snapshots do not update after new constraints are pushed.

## Test/Build Signals
NLL region inference tests and borrowck UI diagnostics exercise this path. Debug/perf tests may notice changes in constraint logging order or graph construction behavior.
