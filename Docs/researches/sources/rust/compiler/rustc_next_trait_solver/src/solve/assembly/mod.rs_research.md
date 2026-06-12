# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/assembly/mod.rs

## Purpose

`solve/assembly/mod.rs` contains shared candidate assembly logic for trait-like and projection-like goals. It gathers possible ways to prove a goal from environment bounds, alias bounds, built-in rules, object bounds, impls, coherence assumptions, and registered opaque hidden types.

## Important APIs and Data Structures

- `Candidate` stores a `CandidateSource`, canonical response, and `CandidateHeadUsages`.
- `GoalKind` abstracts over goal predicates that have a self type and trait ref, with hooks for matching assumptions, impls, built-ins, aliases, and error candidates.
- `AssembleCandidatesFrom` selects all sources or only environment/alias-bound sources.
- `FailedCandidateInfo` records head usages from failed param-env candidates.
- `AllowInferenceConstraints` controls specialization filtering.
- Major `EvalCtxt` methods include `assemble_and_evaluate_candidates()`, `assemble_and_merge_candidates()`, `filter_specialized_impls()`, and `forced_ambiguity()`.

## Control Flow

Candidate assembly starts by structurally normalizing the self type. If it remains an inference variable, the solver tries registered opaque hidden-type guidance and otherwise emits forced ambiguity. In coherence mode, an unknowable trait ref can immediately produce an ambiguous coherence candidate. Otherwise the solver assembles alias-bound and param-env candidates, then, when allowed, built-in candidates, user impl candidates, and object-bound candidates.

Param-env candidates are probed, matched against the goal, evaluated, and classified as global or non-global after lazy normalization. Alias-bound assembly recursively explores item bounds for projection/opaque self types and nested projection self types. Built-in assembly dispatches by solver lang item and auto/alias trait status. Impl assembly iterates relevant impls and skips default impls. Object-bound assembly uses dynamic type bounds and elaborated supertraits. Normalization-related goals merge candidates differently depending on how the underlying trait goal was proven.

## Dependencies

This module depends on `rustc_type_ir` solver result types, lang items, typing modes, candidate head usage tracking, type folding/visiting, elaboration, and alias-bound kinds. It depends on sibling `structural_traits`, `trait_goals::TraitGoalProvenVia`, inspection probes, and the local `SolverDelegate`/`EvalCtxt` infrastructure.

## Integration Points

Trait goals, projection goals, host-effect goals, and normalization goals use this module to enumerate and merge candidates. It integrates with proof-tree inspection, coherence checks, specialization, object safety/dyn bounds, RPITIT cycle avoidance via `EnvAndBounds`, opaque hidden-type inference guidance, and search-graph head usage tracking.

## Risks

Candidate ordering and filtering are semantically sensitive. Param-env and alias-bound candidates can shadow impls; changing that can cause cycles or inference regressions. Forced ambiguity around opaque hidden types is an intentional incomplete inference guide. Specialization filtering assumes constraints from specializing impls are acceptable in the selected mode. Recursive alias-bound assembly has a FIXME for possible infinite recursion. Global/non-global param-env classification relies on lazy normalization and recursion limits.

## Test and Build Signals

Signals include next-solver tests for where-bound shadowing, alias-bound normalization, object candidates, auto traits, built-in lang item traits, specialization, RPITIT inference cycles, opaque non-defining uses, coherence unknowable ambiguity, candidate merging/floundering, and proof-tree inspection output.
