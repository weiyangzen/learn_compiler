# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/type_op/mod.rs

## Purpose

`type_op/mod.rs` defines the NLL type-operation framework. Type ops execute a focused type-system action, prove generated obligations, and return both the action result and region constraints for the NLL region solver. The module also defines the canonical-query-based `QueryTypeOp` abstraction used by concrete operations such as normalization, proving predicates, dropck, implied bounds, and user type ascription.

## Important APIs/Data Structures

- Submodules: `ascribe_user_type`, `custom`, `implied_outlives_bounds`, `normalize`, `outlives`, and `prove_predicate`.
- Re-export: `pub use rustc_middle::traits::query::type_op::*`.
- `TypeOp<'tcx>` trait:
  - associated `Output` and `ErrorInfo`
  - `fully_perform(self, infcx, root_def_id, span)`
- `TypeOpOutput<'tcx, Op>`:
  - `output`
  - optional `constraints`
  - optional `error_info`
- `QueryTypeOp<'tcx>` trait:
  - associated `QueryResponse`
  - `try_fast_path`
  - `perform_query`
  - `perform_locally_with_next_solver`
  - shared `fully_perform_into`
- Blanket `TypeOp` implementation for `ParamEnvAnd<'tcx, Q>` where `Q: QueryTypeOp<'tcx>`.

## Control Flow

For old-solver query type ops, the blanket `fully_perform` creates region-constraint storage, calls `scrape_region_constraints`, invokes `Q::fully_perform_into`, registers obligations returned from the canonical query response, merges region constraints scraped from side effects with query response constraints, and returns a `TypeOpOutput`.

`fully_perform_into` first tries `try_fast_path` unless trait-solver fast paths are disabled. If no fast path applies, it canonicalizes `ParamEnvAnd<Q>`, calls the concrete tcx query through `perform_query`, instantiates the NLL query response and region obligations, and returns the value, canonical error info, obligations, and certainty.

When the next trait solver is enabled, the blanket `fully_perform` avoids old canonical query caching. It runs the operation locally through `scrape_region_constraints`, optionally applies the same fast path, and otherwise calls `perform_locally_with_next_solver`.

## Dependencies

- Uses canonical query types and `QueryRegionConstraints` from the inference layer.
- Uses `InferCtxt` canonicalization and NLL query-response instantiation.
- Uses `ObligationCtxt` and `custom::scrape_region_constraints` for local obligation evaluation and region scraping.
- Uses `ParamEnvAnd`, `TyCtxt`, and `TypeFoldable` from rustc-middle.
- Uses `ErrorGuaranteed` for type-op failure reporting.

## Integration Points

- MIR borrowck/NLL invokes `TypeOp::fully_perform` to collect both operation results and region constraints.
- Concrete query type ops in sibling modules supply the actual query provider or local next-solver logic.
- The new-solver path intentionally bypasses tcx canonical type-op queries because solver caching is internal and the old canonicalizer cannot preserve all local state such as predefined opaques.
- `error_info` stores the canonical query input so diagnostics can rerun some operations with better spans.

## Risks

- Fast paths must be semantically complete: they skip canonical queries, obligations, and region constraints.
- The old canonicalizer loses some local state; this is why next-solver operations run locally. Accidentally routing next-solver ops through old queries can mishandle opaques or defining anchors.
- Region constraints can come both from canonical query responses and scraped side effects, so merge order and emptiness checks matter.
- `certainty` is returned from `fully_perform_into` but ignored by the blanket old-solver `fully_perform`; concrete operations must not rely on it being surfaced there.

## Test/Build Signals

- NLL type-op tests for normalization, predicate proving, dropck outlives, implied bounds, and user type ascription exercise the framework.
- Next-solver mode tests should confirm local execution produces the same region constraints as old canonical query execution.
- Diagnostic rerun tests exercise `error_info` preservation.
- Assertion or delayed-bug failures in `scrape_region_constraints` often indicate type-op framework misuse.
