# Research: sources/rust/compiler/rustc_borrowck/src/nll.rs

## Purpose
This file is the NLL entry point used after MIR type checking has produced region constraints. It renumbers MIR regions into inference variables, builds and solves `RegionInferenceContext`, optionally emits or runs legacy Polonius facts, optionally computes `-Zpolonius=next` loan liveness context, and writes NLL-oriented MIR dumps and `#[rustc_regions]` diagnostics.

## Important APIs/Data Structures
- `NllOutput<'tcx>` returns `regioncx`, optional legacy `polonius_input` and `polonius_output`, closure requirements, `RegionErrors`, and optional `PoloniusContext`.
- `replace_regions_in_mir` creates `UniversalRegions`, renumbers body/promoteds with `renumber::renumber_mir`, and may dump the `renumber` MIR pass.
- `compute_closure_requirements_modulo_opaques` solves a temporary region graph before opaque type handling when closure requirements are needed by member constraints.
- `compute_regions` is the primary solver orchestration API.
- `dump_nll_mir`, `emit_nll_mir`, and `dump_annotation` provide textual and graphviz debugging output.
- `ConstraintDescription` is a small reporting trait used by constraints.

## Control Flow
`compute_regions` first decides whether legacy Polonius output is requested by consumers or `-Zpolonius=legacy`. It lowers placeholder-aware constraints, emits legacy Polonius facts if a fact store exists, builds `RegionInferenceContext`, and, for `-Zpolonius=next`, asks `PoloniusContext::compute_loan_liveness` to compute live loans before normal solving. If fact dumping is enabled, it writes `.facts` files per body; if legacy Polonius analysis is enabled, it selects the algorithm from `POLONIUS_ALGORITHM` defaulting to `Hybrid` and computes `polonius_engine::Output`. Finally it solves NLL constraints and packages the results.

Dumping flow is separate: `dump_nll_mir` creates a `MirDumper`, injects `emit_nll_mir` as extra data, dumps `.mir`, and writes graphviz files for raw constraints and SCCs. `emit_nll_mir` writes free-region mappings, inferred region values, closure requirements, and the borrow set before the CFG.

## Dependencies
The file depends on `BorrowCheckRootCtxt`, `BorrowckInferCtxt`, `BorrowSet`, `MoveData`, `DenseLocationMap`, `UniversalRegionRelations`, placeholder lowering, region inference, MIR pretty dumping, and `polonius_engine`. It also consumes compiler flags from `tcx.sess.opts.unstable_opts` and an environment variable for legacy Polonius algorithm selection.

## Integration Points
`lib.rs` calls `replace_regions_in_mir` during region-constraint collection and `compute_regions` during the actual borrow-check phase. The `consumers` API receives `NllOutput` artifacts through `BodyWithBorrowckFacts`. `polonius::legacy::emit_facts` and `PoloniusContext` connect this file to both legacy and next-generation Polonius code paths. MIR dump tests and `#[rustc_regions]` UI diagnostics depend on this file’s output formatting.

## Risks
`compute_closure_requirements_modulo_opaques` clones constraints and relations as a FIXME notes, which can be costly. `POLONIUS_ALGORITHM` is unwrapped after parsing, so invalid values can panic. Dump formatting is test-sensitive. The path where both legacy facts and next Polonius context are active must keep fact emission, loan liveness, and region solving in the correct order. Closure requirement formatting relies on `ClosureOutlivesSubjectTy` region instantiation staying consistent with the enclosing closure mapping.

## Test/Build Signals
Relevant signals are borrowck/NLL UI tests, `-Zdump-mir=nll` blessed dumps, `#[rustc_regions]` diagnostics, Polonius fact dump tests using `-Znll-facts`, and any tests toggling `-Zpolonius=legacy` or `-Zpolonius=next`. Build failures would likely surface as query provider/type mismatches, MIR dumper API drift, or polonius fact type mismatches.
