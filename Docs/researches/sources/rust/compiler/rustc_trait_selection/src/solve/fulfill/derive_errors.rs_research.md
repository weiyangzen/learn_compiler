# Research: sources/rust/compiler/rustc_trait_selection/src/solve/fulfill/derive_errors.rs

## Purpose
This file derives user-facing fulfillment errors from next-solver failures. Instead of always reporting the root failed obligation, it walks proof trees to find the most relevant leaf obligation and computes the appropriate `FulfillmentErrorCode`.

## Important APIs and Data Structures
- `fulfillment_error_for_no_solution`, `fulfillment_error_for_stalled`, and `fulfillment_error_for_overflow` are the entry points used by `fulfill.rs`.
- `find_best_leaf_obligation` resolves variables, visits the proof tree, and deeply normalizes the selected obligation for diagnostics.
- `BestObligation` implements `ProofTreeVisitor` and carries the current derived obligation plus whether ambiguities should be considered.
- `ChildMode` controls how nested goals inherit or derive `ObligationCause` for trait, host-effect, or pass-through contexts.
- `derive_cause` and `derive_host_cause` build `ImplDerived`, `BuiltinDerived`, and host-effect cause chains.

## Control Flow
For no-solution errors, the file first finds a leaf obligation, then maps its predicate kind to a fulfillment code such as projection mismatch, const arg wrong type, subtype mismatch, or unimplemented selection. For stalled obligations, it probes a fresh root evaluation to distinguish ambiguity from overflow and decides whether to refine the obligation. Proof-tree traversal filters candidates differently for ambiguity versus true errors, skips uninteresting or shadowed paths, manually expands well-formed goals, detects failures hidden in self-type normalization, detects non-well-formed associated items, and handles higher-ranked projection failures. When walking candidate nested goals, it derives obligation causes from impl where-clauses or builtin candidates where possible.

## Dependencies
The module depends on proof-tree inspection APIs from `solve::inspect`, the `SolverDelegate` evaluator, next-solver `MaybeCause`/`MaybeInfo`, selection error types, type errors, lang items, well-formed obligation generation from `traits::wf`, and diagnostic normalization from `deeply_normalize_for_diagnostics`.

## Integration Points
`FulfillmentCtxt` calls these functions when converting `NextSolverError` to `FulfillmentError`. The selected obligation and derived cause are then consumed by the broader trait error-reporting pipeline. Proof-tree analysis is the bridge between solver internals and old-style fulfillment diagnostics.

## Risks
The visitor uses probes and inference fudging because proof-tree traversal can otherwise apply constraints while exploring candidates. Several comments mark behavior as FIXME or hacky, especially around shadowed where-bounds, overflows, `NormalizesTo`, rigid aliases, and higher-ranked projection leak checks. Incorrect candidate filtering can report a misleading nested obligation or miss the actual cause. The code intentionally avoids walking into `#[diagnostic::do_not_recommend]` impls.

## Test and Build Signals
UI tests for trait errors, projection errors, ambiguous obligations, overflow diagnostics, impl where-clause notes, host-effect obligations, and higher-ranked projection failures are the main signal. Internal compiler assertions would catch impossible successful goals during ambiguity collection or unsupported predicate shapes.
