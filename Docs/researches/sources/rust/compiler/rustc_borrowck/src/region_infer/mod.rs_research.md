# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/mod.rs

## Purpose

`region_infer/mod.rs` is the core NLL region inference engine for borrow checking. It owns region definitions, liveness data, outlives constraints, SCC condensation, final region values, type tests, universal-region relations, error detection, closure requirement propagation, and diagnostic path/blame search.

## Important APIs and Data Structures

- `RegionInferenceContext<'tcx>` stores `definitions`, `liveness_constraints`, raw constraints, `constraint_graph`, `constraint_sccs`, SCC annotations, universe causes, `scc_values`, `type_tests`, and `universal_region_relations`.
- `RegionDefinition` records each region variable's `NllRegionVariableOrigin`, universe, and optional external name.
- `Representative` selects the preferred `RegionVid` for an SCC, favoring free regions, then placeholders, then existentials.
- `TypeTest` represents deferred type-outlives obligations such as `T: 'r` that are checked after solving rather than used to grow region values.
- `RegionRelationCheckResult`, `Trace`, and `BlameConstraint` support propagation/error classification and diagnostics.
- Public or crate-visible query methods include `region_contains`, `first_non_contained_inclusive`, `region_value_str`, `eval_equal`, `eval_outlives`, `constraint_path_to`, `best_blame_constraint`, `universe_info`, `constraint_sccs`, and Polonius live-loan helpers.

## Control Flow

`RegionInferenceContext::new` receives lowered constraints from placeholder handling, builds the normal constraint graph, initializes `RegionValues` per SCC from liveness, and seeds free regions/placeholders via `init_free_and_bound_regions`. Free regions get all CFG points plus their own universal-region end element; placeholders get their placeholder element; existentials start empty.

`solve` is the main entry point. It propagates outlives constraints across the SCC DAG, checks type tests, then either consumes Polonius subset errors or checks universal regions directly. Nested bodies collect unmet outlives constraints as `ClosureRegionRequirements`; non-nested bodies buffer `RegionErrors`.

Constraint propagation walks SCCs and unions successor values into predecessor values for each edge `A: B`. Later checks determine whether those grown values are legally expressible by known universal-region relations. Free regions are checked for unexpected universal regions in their values, placeholders are checked for illegal elements, and type tests are evaluated with `VerifyBound` logic.

Diagnostic paths are found with breadth-first search through the constraint graph. `best_blame_constraint` ranks path constraints by diagnostic usefulness, handles opaque-type and unnameable-placeholder indirections, and produces the obligation cause used by downstream error reporting.

## Dependencies

This module depends on MIR bodies, locations, locals, constraint categories, universal regions, liveness values, placeholder lowering annotations, Polonius outputs, `NormalConstraintGraph`, `OutlivesConstraintSet`, `Sccs`, `RegionErrors`, `UniverseInfo`, `VerifyBound`, `GenericKind`, and type folding utilities. Its submodules include `dump_mir`, `graphviz`, `opaque_types`, `reverse_sccs`, and `values`.

## Integration Points

The module is fed by MIR type checking and placeholder lowering, then consumed by borrow-check diagnostics, closure requirement propagation, Polonius modes, unstable external consumers, opaque-type naming diagnostics, and debug graph/MIR dumps. `root_cx.rs` drives the high-level sequencing that eventually calls region solving for each body.

## Risks

SCC direction and propagation order are soundness-sensitive because `A: B` must transfer all of `B` into `A`. Universal-region checks must avoid over-reporting while still catching constraints that grew free regions beyond known bounds. Closure propagation is conservative and can reject valid code if upper/lower bound approximation changes. Placeholder nameability and promotion-to-static behavior are delicate for higher-ranked lifetimes. Diagnostic path selection is not soundness-critical but can mask the true source of region errors if categories or opaque constraints are mishandled.

## Test and Build Signals

Build signals include successful borrowck compilation across normal NLL, legacy Polonius, `-Zpolonius=next`, closures, coroutines, higher-ranked lifetimes, and opaque types. Behavioral signals include correct lifetime errors for invalid returns, correct propagation from nested closures, no duplicate type-test diagnostics, stable blame spans, valid `#[rustc_regions]`/debug output, and live-loan queries working only when Polonius next data is available.
