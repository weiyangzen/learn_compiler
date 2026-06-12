# Research: sources/rust/compiler/rustc_mir_transform/src/post_analysis_normalize.rs

## Purpose
This required pass normalizes MIR after analysis using `TypingMode::PostAnalysis`, revealing opaque types and normalizing type/const operands before runtime MIR lowering.

## Important APIs/Data Structures
The pass type is `PostAnalysisNormalize`; mutation is handled by `PostAnalysisNormalizeVisitor<'tcx>`. It stores `TyCtxt` and a post-analysis `ty::TypingEnv`.

## Control Flow
`run_pass` builds `TypingEnv::post_analysis(tcx, body.source.def_id())` and visits the body preserving CFG. `visit_place` removes `OpaqueCast` projections when the next trait solver is not globally enabled. `visit_const_operand` and `visit_ty` attempt `try_normalize_erasing_regions` and update operands/types on success.

## Dependencies
The file depends on MIR mutation visitors, `ty::{TypingEnv, Unnormalized}`, `Ty`, and `TyCtxt` normalization APIs.

## Integration Points
It runs at the analysis-to-runtime boundary. Later passes operate on post-analysis-normalized MIR and can assume many opaques have been replaced by hidden types.

## Risks
The pass intentionally tolerates failed normalization because impossible where-clauses can be present. Hard-failing would regress diagnostics and compilation. Removing `OpaqueCast` under the wrong trait-solver mode could erase information still needed by type reasoning.

## Test/Build Signals
Useful signals are MIR validation around the analysis-to-runtime phase change, tests with opaque types and associated type projections, and regressions around impossible predicates such as the referenced issue in comments.
