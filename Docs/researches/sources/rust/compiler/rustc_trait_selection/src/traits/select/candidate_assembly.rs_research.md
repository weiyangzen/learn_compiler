# Research: sources/rust/compiler/rustc_trait_selection/src/traits/select/candidate_assembly.rs

## Purpose

`candidate_assembly.rs` implements old-solver trait candidate assembly. Given a trait obligation, it gathers possible ways the obligation could hold: explicit impls, caller bounds, object bounds, projection item bounds, auto impls, trait aliases, and many builtin lang-item candidates.

## Important APIs/Data Structures

- Main entry point: `SelectionContext::assemble_candidates`.
- Candidate sink: `SelectionCandidateSet<'tcx>` with candidate vector plus ambiguity flag.
- Inputs:
  - `TraitObligationStack`
  - `PolyTraitObligation<'tcx>`
  - `PredicateObligation<'tcx>` for nested evaluation
- Candidate variants imported from `SelectionCandidate::*`, including impl, builtin, object, projection, closure, coroutine, future, iterator, async, tuple, transmutability, auto-impl, and field candidates.
- Important helpers include `assemble_candidates_from_impls`, `assemble_candidates_from_caller_bounds`, `assemble_candidates_from_object_ty`, `assemble_candidates_from_auto_impls`, `assemble_candidates_for_unsizing`, and lang-item-specific assembly routines.

## Control Flow

`assemble_candidates` resolves obligation variables, returns immediate ambiguity if the self type is an inference type variable, then branches on predicate polarity. Negative predicates only consider trait aliases, impls, and caller bounds. Positive predicates first handles trait aliases, then dispatches on lang item to add builtin or special candidates.

For `Copy`, `Clone`, and `TrivialClone`, it gathers user impls and builtin copy/clone candidates. For `Sized`, `MetaSized`, `Unsize`, `Destruct`, `Transmute`, `Tuple`, `FnPtr`, `BikeshedGuaranteedNoDrop`, and `Field`, it calls dedicated builtin assembly. For coroutine/future/iterator/async/fn traits, it adds compiler-generated candidates before checking ordinary impls and object candidates. Finally it considers projection self-type bounds, caller bounds, and auto impls.

`assemble_candidates_from_impls` iterates tcx relevant impls for the trait and self type, uses fast reject on args, skips default impls, applies special rejection for `impl<T: FnPtr> Trait for T`, and probes `match_impl` before pushing `ImplCandidate`.

`assemble_candidates_from_caller_bounds` scans `param_env.caller_bounds`, filters trait clauses by polarity, trait def id, and fast-reject arg unification, then calls `where_clause_may_apply`.

`assemble_candidates_from_projected_tys` handles `Self` types that are projection or opaque aliases by iterating item bounds and pushing projection candidates when normalized trait refs may match.

`assemble_candidates_from_object_ty` extracts dynamic principal and auto trait bounds and pushes builtin object or upcast object candidates for matching supertraits.

Builtin helpers add candidates for closures, coroutine closures, function pointers/defs, unsizing and trait upcasting, auto traits, built-in sizedness, tuple, function pointer marker trait, no-drop marker, and field-representing ADTs.

## Dependencies

- Uses `SelectionContext` matching and evaluation methods such as `match_impl`, `where_clause_may_apply`, `match_normalize_trait_ref`, `match_upcast_principal`, and `evaluate_root_obligation`.
- Uses `DeepRejectCtxt` for fast candidate rejection.
- Uses `rustc_middle::ty` lang items, coroutine metadata, object principal data, auto traits, ADTs, field representation, and sizedness kinds.
- Uses utility functions for supertraits and lazy sizedness elaboration.
- Uses `InferCtxtExt::evaluate_obligation` for built-in `Field` candidate preconditions.

## Integration Points

- This is the first major phase of old-solver selection; later selection phases winnow and confirm the assembled candidates.
- `project.rs` depends on selection results from this pipeline when resolving associated item projections from impls and builtins.
- Builtin candidates must stay synchronized with confirmation logic and with new-solver builtin trait implementations.
- Object and unsizing candidates integrate with trait upcasting and dynamic trait object metadata.
- Auto trait candidate assembly is tied to coherence rules, orphan assumptions, opaque-type defining scopes, coroutine movability, and unsafe-field checks.

## Risks

- Candidate ordering and inclusion affect ambiguity and diagnostics. Adding broad candidates too early can hide better where-clause or impl answers.
- Self type variables are treated as ambiguous before impl iteration to avoid matching every impl; changing this could cause large performance regressions.
- Lang-item-specific logic is duplicated with confirmation and new-solver code, especially for async closures, coroutine traits, `Field`, and `Pointee`.
- Auto trait handling is subtle for dynamic types, foreign types, opaque types, coroutines, and unsafe traits.
- `reject_fn_ptr_impls` intentionally suppresses misleading blanket impl candidates; incorrect rejection can either lose valid impls or produce bad diagnostics.
- Unsizing and trait upcasting candidate assembly has region, auto-trait, and principal-trait compatibility constraints that must line up with confirmation.

## Test/Build Signals

- Trait selection tests for builtin traits (`Sized`, `Copy`, `Clone`, `Unsize`, `Tuple`, `FnPtr`, `Destruct`, `Transmute`, `Field`) signal this module.
- Closure, async closure, coroutine, future, iterator, async iterator, and function pointer tests exercise lang-item candidate paths.
- Auto trait tests involving opaques, trait objects, coroutines, foreign types, unsafe fields, and default auto traits exercise auto-impl assembly.
- Object safety and trait upcasting coercion tests exercise object and unsizing candidates.
- Performance regressions may appear if self-type inference variables no longer take the early ambiguity path or fast reject is weakened.
