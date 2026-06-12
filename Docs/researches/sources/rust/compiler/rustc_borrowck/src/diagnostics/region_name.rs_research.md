# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/region_name.rs

## Purpose

`region_name.rs` assigns user-facing names to internal borrow-checker region variables and highlights the source spans that explain those names. It turns `RegionVid`s into named lifetimes like `'a`/`'static` or synthesized names like `'1` for anonymous regions in arguments, upvars, returns, yields, async functions, impl signatures, and argument-position impl Trait predicates.

## Important APIs and Data Structures

- `RegionName` stores the displayed `Symbol` plus a `RegionNameSource`.
- `RegionNameSource` records where the name came from: named early/late params, `'static`, closure environment, argument, upvar, output, yield type, async fn, or impl signature.
- `RegionNameHighlight` describes how anonymous-region spans are highlighted: matched HIR type, matched ADT generic segment, missing type annotation, or occluded type display.
- `RegionName::was_named`, `span`, and `highlight_region_name` classify and label names for diagnostics.
- `MirBorrowckCtxt::give_region_a_name` is the memoized public naming entry point.
- `synthesize_region_name` creates monotonic synthetic names.
- Matching helpers include `give_name_from_error_region`, `give_name_if_anonymous_region_appears_in_arguments`, `give_name_if_anonymous_region_appears_in_upvars`, `give_name_if_anonymous_region_appears_in_output`, `give_name_if_anonymous_region_appears_in_yield_ty`, `give_name_if_anonymous_region_appears_in_impl_signature`, `give_name_if_anonymous_region_appears_in_arg_position_impl_trait`, `highlight_if_we_can_match_hir_ty`, and `match_adt_and_segment`.

## Control Flow

`give_region_a_name` asserts that the input is universal, checks the memoized `region_names` map, and tries naming strategies in priority order. It first maps through `to_error_region` to recover named early/late params, `'static`, or closure environment lifetimes. If that fails, it searches for the region in function/closure arguments, captured upvars, output type, yield type, impl signatures, and argument-position impl Trait predicate contexts.

For anonymous argument/output regions, the code tries to structurally match internal `Ty` values to HIR type annotations so it can highlight the exact `&` or generic lifetime segment. If there is no usable HIR type annotation, it formats the type with a highlighted region vid and labels the argument/output span. Upvar naming first tries to match a captured parent function parameter back to a named lifetime in the parent signature before synthesizing an upvar-based name.

`highlight_region_name` later interprets the recorded source to add labels/notes to a diagnostic. This separates name selection from diagnostic emission while preserving exact spans and explanatory wording.

## Dependencies

The file depends on `MirBorrowckCtxt`, `RegionInferenceContext` helpers exposed through `regioncx`, universal-region `DefiningTy`, HIR nodes and signatures, `TyCtxt`, type folding/printing data, `RegionHighlightMode`, `GenericArgsRef`, `Unnormalized` predicates, and diagnostics via `rustc_errors::Diag`.

## Integration Points

Region names are consumed by `region_errors.rs`, `outlives_suggestion.rs`, opaque-type diagnostics, and any borrowck diagnostic that needs stable lifetime names. The helper methods `mir_def_id` and `mir_hir_id` are shared across diagnostics. The naming cache in `MirBorrowckCtxt` ensures repeated labels use the same synthetic name.

## Risks

The highest risk is mismatching internal types to HIR syntax, especially for aliases, elided lifetimes, opaque/future lowering, closure captures, destructuring parameters, partial captures, and impl Trait predicates. Synthetic naming is not idempotent unless routed through `give_region_a_name`; callers that invoke `synthesize_region_name` directly can disturb numbering. Some fallback labels expose formatted types rather than exact source lifetimes, which can be less helpful or affected by pretty-printing changes.

## Test and Build Signals

Signals include UI tests for named and anonymous lifetimes in arguments, closure upvars, closure returns, async fn/block/closure returns, gen/async-gen returns, yield types, impl `'_` signatures, argument-position impl Trait captures, ADT generic lifetime highlighting, and occluded opaque/future types. Build signals include compatibility with HIR `TyKind`, closure/coroutine kind variants, type printer highlighting, and `RegionNameSource` consumers.
