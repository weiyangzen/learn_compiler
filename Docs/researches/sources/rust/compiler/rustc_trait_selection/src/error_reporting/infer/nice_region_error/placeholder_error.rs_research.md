# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/placeholder_error.rs

## Purpose

This file produces tailored diagnostics for higher-ranked trait bound and placeholder lifetime mismatches. Instead of reporting a raw placeholder region conflict, it compares expected and actual trait references, highlights the relevant lifetimes, and explains whether an implementation applies to all lifetimes or only to some specific lifetime.

## Important APIs/data structures

- `Highlighted<T>` wraps a printable type value with a `RegionHighlightMode` and namespace so highlighted lifetimes render as numbered placeholders in diagnostics.
- `NiceRegionError::try_report_placeholder_conflict` pattern-matches region resolution errors that contain `RePlaceholder` regions.
- `try_report_trait_placeholder_mismatch` filters the case to matching trait refs with the same trait `DefId`.
- `report_trait_placeholder_mismatch` builds `TraitPlaceholderMismatch`.
- `explain_actual_impl_that_was_found` returns `ActualImplExplNotes` describing the expected and actual impl relationship.

## Control flow

The top-level matcher handles several region error shapes: `SubSupConflict` with two placeholders, one placeholder, placeholder on the opposite origin, `UpperBoundUniverseConflict`, and `ConcreteFailure` with placeholders. It normalizes those into optional inference variable, sub placeholder, and sup placeholder inputs. The trait mismatch path only proceeds for `ValuePairs::TraitRefs` where expected and found share a trait definition. The reporter resolves variables in the expected and actual trait refs, scans free regions to assign small numeric highlight slots, checks whether the inference variable appears in the self types, then creates notes that choose active or passive wording based on where placeholders and inference variables appear.

## Dependencies

The file depends on interned region representation (`Interned(RePlaceholder(_))`), trait-ref value pairs, obligation cause codes, type printing machinery, and structured diagnostics in `crate::errors`. It also uses `TyCtxt::for_each_free_region` and `any_free_region_meets` to decide which regions appear in printed values.

## Integration points

`mod.rs` invokes this reporter in both NLL and full nice-region paths. `trait_impl_difference.rs` reuses `Highlighted` to render function signatures with highlighted unnamed lifetimes. The diagnostics created here are part of the trait selection error surface for HRTB mismatches.

## Risks

The match ordering is explicitly sensitive. Broad cases before narrow ones would lose information about which placeholder was sub or sup. Highlight numbering is derived from traversal order and presence checks, so changes to trait-ref structure or free-region iteration may affect stderr output. The `no_bound_vars` heuristic mentioned in comments is approximate, and cases where placeholders originate outside the compared value pair may still be hard to explain precisely.

## Test/build signals

UI tests should cover HRTB mismatches with two placeholders, one placeholder, placeholders inside nested function types, placeholders in self types, closure self types implementing `Fn` traits, and where-clause versus direct call sites. Build signals include successful printing through `FmtPrinter` and stable structured diagnostic variants for `TraitPlaceholderMismatch` and `ActualImplExplNotes`.
