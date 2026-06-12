# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/find_use.rs

## Purpose

This file searches forward through MIR from a starting `Location` to find the first meaningful use or drop that explains why a region is live. It is used by borrow diagnostics to turn region liveness into a concrete `Cause`, such as "this local is used here" or "this local is dropped here."

## Important APIs/Data Structures

- `find(body, regioncx, tcx, region_vid, start_point) -> Option<Cause>` is the module entry point.
- `UseFinder` holds the MIR body, region inference context, type context, target `RegionVid`, and starting location.
- `DefUseVisitor` inspects locals at one MIR statement or terminator and records a `DefUseResult`.
- `DefUseResult` distinguishes `Def`, `UseLive { local }`, and `UseDrop { local }`.
- The traversal uses `VecDeque<Location>` as a work queue and `FxIndexSet<Location>` as a deterministic visited set.

## Control Flow

`find` constructs `UseFinder` and calls its `find` method. The search starts at `start_point`. Each queued point is ignored if `regioncx.region_contains(region_vid, point)` is false, since the target region is not live there. Already visited points are skipped.

For a remaining point, the code builds a `DefUseVisitor` and visits exactly the statement at `statement_index` or the terminator when the index equals the number of statements in the block. The visitor checks each local's type for free regions matching the target `RegionVid`. If a matching local is found, it categorizes the current `PlaceContext` through `def_use::categorize`.

If the statement is a definition, the search does not continue from that point. If it is a normal use, `Cause::LiveVar(local, point)` is returned. If it is a drop use, `Cause::DropVar(local, point)` is returned. If no relevant local use is found, the search proceeds to the next statement within the block or to terminator successors.

Terminator successor traversal filters out cleanup unwind edges by comparing the terminator's unwind action with `UnwindAction::Cleanup`. This keeps explanations on normal control-flow paths rather than cleanup-only paths.

## Dependencies

The module depends on MIR traversal and structure from `rustc_middle::mir`, type-region inspection from `TyCtxt::for_each_free_region`, `RegionInferenceContext::region_contains`, and borrow-checker def-use categorization from `crate::def_use::{categorize, DefUse}`. The result type is `crate::region_infer::Cause`.

## Integration Points

`explain_borrow.rs` calls `find_use::find` from `MirBorrowckCtxt::explain_why_borrow_contains_point`. The returned `Cause` determines whether diagnostics explain a borrow as live because of a later local use, a drop, or a fallback free-region constraint.

The function is intentionally narrow: it reports the first visible use/drop of a local whose type contains the target region. More elaborate span reconstruction is handled by callers using `move_spans`, `borrow_spans`, and `later_use_kind`.

## Risks

The search is based on type regions in local declarations, so it only sees locals whose type mentions the target region. If future MIR or type representation changes hide regions differently, explanations may degrade.

Definitions stop path exploration for that point. This matches the def-use intent but makes correctness depend on `def_use::categorize` being accurate for all relevant `PlaceContext` variants.

The traversal excludes cleanup unwind paths. That is useful for user-facing explanations but could miss a technically live drop on cleanup-only control flow. Diagnostic clarity is prioritized here.

## Test/Build Signals

Signals come from borrow-check UI tests where a later use or drop is selected as the explanation for a region. Tests involving control flow, drops, reassignments, and unwind-like MIR lowering are relevant. Compiler build failures would indicate MIR visitor, `PlaceContext`, `DefUse`, or `RegionInferenceContext` API changes.
