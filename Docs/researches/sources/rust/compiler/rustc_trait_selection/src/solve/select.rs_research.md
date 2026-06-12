# Research: sources/rust/compiler/rustc_trait_selection/src/solve/select.rs

## Purpose
This file adapts next-solver proof-tree results into the legacy `SelectionContext::select` result shape. It allows existing selection consumers to obtain `ImplSource` values from next-solver candidate analysis.

## Important APIs and Data Structures
- `InferCtxtSelectExt::select_in_new_trait_solver` is the extension method called from the trait selection context.
- `Select` is a proof-tree visitor that returns `SelectionResult<Selection>`.
- `candidate_should_be_dropped_in_favor_of` performs limited winnowing between successful candidates.
- `to_selection` converts an `InspectCandidate` into an `ImplSource` with nested obligations.

## Control Flow
`select_in_new_trait_solver` asserts next-solver mode, evaluates a proof tree for the trait obligation, and runs the `Select` visitor. The visitor filters candidates to successful results. No candidates become `SelectionError::Unimplemented`; one candidate is converted directly. Multiple candidates remain ambiguous if the root result is only maybe-certain. For definite success, the code performs limited winnowing by dropping lower-priority builtin object/upcasting candidates, non-dyn candidates in favor of dyn object candidates, and specialized impls in favor of specializing impls. `to_selection` rejects candidates with maybe shallow certainty, instantiates nested goals when the full candidate is still maybe, and constructs user-defined, builtin, or param `ImplSource` variants.

## Dependencies
The module depends on proof-tree inspection, next-solver `Goal`/`Certainty`/`CandidateSource`, legacy trait selection types such as `ImplSource`, `Selection`, and `SelectionError`, `BuiltinImplSource`, and `thin_vec` for nested obligations.

## Integration Points
This is called by the existing `SelectionContext` when the inference context is configured for the next solver. It is therefore a compatibility layer for code that still expects old selection outputs, including vtable/codegen-oriented consumers.

## Risks
The file explicitly states its winnowing is more limited than the old solver. That can produce more `Ok(None)` ambiguous results in polymorphic contexts, which callers must tolerate. Impl-argument extraction for impl candidates rematches through proof-tree steps and has FIXME notes. Unexpected probe kinds in `to_selection` are span bugs.

## Test and Build Signals
Trait selection tests comparing old/new solver behavior, codegen selection, object candidate ordering, specialization, and dyn `Any` interactions are important. Ambiguity regressions may show up as changed `Ok(None)` behavior rather than hard errors.
