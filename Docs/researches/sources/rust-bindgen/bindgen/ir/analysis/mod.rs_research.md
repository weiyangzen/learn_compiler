# Research: sources/rust-bindgen/bindgen/ir/analysis/mod.rs

## Purpose

This module defines bindgen's reusable monotone fix-point analysis framework and re-exports the individual IR analyses. It provides the worklist runner used to compute template-parameter usage, derivability, vtables, destructors, type-parameter arrays, floats, and sizedness.

## Important APIs/Data Structures

- `MonotoneFramework` is the core trait. Implementors provide `Node`, `Extra`, `Output`, `new`, `initial_worklist`, `constrain`, and `each_depending_on`.
- `ConstrainResult` reports whether a node update changed analysis state; it supports bit-or composition.
- `analyze<Analysis>` runs the generic worklist loop to fix-point and converts the analysis into its output.
- `generate_dependencies` builds a reversed dependency map from IR trace edges selected by a caller-supplied predicate.
- The module re-exports `UsedTemplateParameters`, `DeriveTrait`, `CannotDerive`, `HasVtable*`, `HasDestructorAnalysis`, `HasTypeParameterInArray`, `HasFloat`, and `Sizedness*`.

## Control Flow

`analyze` constructs an analysis from its extra context, seeds the worklist, pops nodes until empty, and only queues dependents when `constrain` returns `Changed`. `generate_dependencies` iterates allowlisted items, traces their outgoing IR edges, filters to allowlisted sub-items and relevant edge kinds, then records reverse edges so dependents can be reprocessed when a prerequisite changes.

The test module defines a small graph analysis `ReachableFrom` to demonstrate the framework: each node's reachable set grows monotonically and reverse edges requeue predecessors.

## Dependencies

The framework depends on `BindgenContext`, `ItemId`, traversal `Trace`/`EdgeKind`, local `HashMap`, and standard `fmt`/`ops`. Concrete analyses are declared as sibling modules and re-exported for use by the rest of the IR.

## Integration Points

Parsing and context setup run these analyses to populate lookup tables used during codegen and later IR decisions. Every analysis in this directory follows the same contract: finite lattice, monotone `constrain`, and dependency requeueing through reversed IR edges.

## Risks

- The framework assumes monotonicity but cannot enforce it beyond implementor assertions; a bad analysis can fail to terminate.
- `generate_dependencies` only considers allowlisted sub-items, so analyses needing blocklisted reachable items must build custom dependency maps, as `template_params` does.
- Worklist ordering is stack-based and may do redundant work; correctness relies on monotonic convergence, not optimal scheduling.

## Test/Build Signals

The local `monotone` unit test verifies the generic framework on a cyclic graph. Broader signals come from all analyses that use `analyze`, because dependency generation or worklist regressions would surface as incorrect IR lookup results across derive/layout/template tests.
