# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/type_op/prove_predicate.rs

## Purpose

`prove_predicate.rs` implements the `ProvePredicate` type operation. It asks the trait system to prove an arbitrary predicate in a parameter environment, primarily so NLL can collect resulting region constraints and surface failures.

## Important APIs/Data Structures

- Re-exported key: `ProvePredicate<'tcx>`.
- `QueryTypeOp` implementation with `QueryResponse = ()`.
- Fast paths:
  - `sizedness_fast_path`
  - trivially well-formed terms
- Old-solver query: `tcx.type_op_prove_predicate`.
- Next-solver local path registers an `Obligation` in the current `ObligationCtxt`.

## Control Flow

The operation first checks for predicates that are known to hold without solver work. Sizedness predicates handled by `sizedness_fast_path` return `Some(())`, and `WellFormed(term)` predicates return immediately when the term is trivially WF.

If no fast path applies, old-solver execution uses the canonical query framework to call `type_op_prove_predicate`. In next-solver local execution, it simply registers the predicate as an obligation with a dummy cause; the surrounding type-op framework evaluates obligations and scrapes region constraints.

## Dependencies

- Uses `ObligationCtxt` and `Obligation` for local proving.
- Uses `sizedness_fast_path` from the trait infrastructure.
- Uses rustc-middle predicate kinds and `NoSolution`.
- Depends on `type_op/mod.rs` for canonicalization, obligation evaluation, and region constraint extraction.

## Integration Points

- Used by borrowck/NLL when a predicate must be proven as part of type operations or user type ascription.
- The next-solver path relies on `scrape_region_constraints` in the parent framework to evaluate the registered obligation after this function returns.
- Trivial WF and sizedness fast paths avoid creating unnecessary obligations in common cases.

## Risks

- Fast paths must only accept predicates that truly require no obligations or region constraints.
- The next-solver local method only registers the obligation; correctness depends on the caller framework evaluating obligations afterward.
- Dummy spans are sufficient for internal proving but may reduce diagnostic precision unless higher-level callers provide rerun/error info.

## Test/Build Signals

- NLL predicate-proving tests involving `Sized`, WF predicates, and region-producing obligations exercise this file.
- Differences between old-solver query results and next-solver local obligation registration are caught by solver comparison tests.
- Predicate API drift shows up as build failures around `PredicateKind` and `ClauseKind` matching.
