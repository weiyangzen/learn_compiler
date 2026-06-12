# Research: sources/rust/tests/ui/delegation/generics/synth-params-ice-143498.rs

## Purpose
This UI test covers generic handling in experimental `fn_delegation` for `synth-params-ice-143498`. The file
stresses name resolution, synthetic parameters, lifetime ribs, trait method delegation, or regression behavior
around generic substitutions.

## Important APIs/Data Structures
- feature gates: `fn_delegation`, `iter_advance_by`, `iter_array_chunks`, `iterator_try_collect`, `iterator_try_reduce`, `iter_collect_into`, `iter_intersperse`, `iter_is_partitioned`
- delegation reuse sites: line 21: reuse< std::fmt::Debug as Iterator >::*;
- declared items: impl X (line 19), fn main (line 26)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 3
diagnostic markers, with 3 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`, `iter_advance_by`, `iter_array_chunks`, `iterator_try_collect`, `iterator_try_reduce`, `iter_collect_into`, `iter_intersperse`, `iter_is_partitioned`, `iter_map_windows`, `iter_next_chunk`, `iter_order_by`, `iter_partition_in_place`, `trusted_random_access`, `try_find`
- compile flags: `//@ compile-flags: -Z deduplicate-diagnostics=yes`

## Integration Points
- Integrated as a rustc UI test in the `delegation generics` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ compile-flags: -Z deduplicate-diagnostics=yes`; `//@ edition:2024`
- harness expectation: `compile-fail`
- expected diagnostics: 3 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 26 lines
