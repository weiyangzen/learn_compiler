# Research: sources/rust/compiler/rustc_mir_build/src/thir/pattern/check_match.rs

## Purpose
This file performs THIR-based pattern and match validation. It checks match arm usefulness, exhaustiveness, unreachable patterns, irrefutable pattern requirements, `if let` and `let else` lints, never-pattern validity, at-pattern borrow conflicts, binding names that shadow enum variants, and diagnostics for common constant-pattern mistakes.

## Important APIs and Data Structures
`check_match(tcx, def_id)` is the crate-visible entry point. It fetches typeck results and THIR, visits the root expression, then checks parameter patterns for irrefutability.

`MatchVisitor` implements `rustc_middle::thir::visit::Visitor` over a THIR body. It tracks `tcx`, `typing_env`, `typeck_results`, THIR reference, current HIR source, current `LetSource`, arenas for pattern-analysis values, and the first fatal checking error.

`RefutableFlag` separates refutable and irrefutable contexts. `LetSource` records whether a `let` pattern came from plain `let`, `if let`, `while let`, `let else`, guards, or else-if chains.

The file bridges THIR `Pat` values into `rustc_pattern_analysis::rustc::DeconstructedPat`, `MatchArm`, and `UsefulnessReport` through `lower_pattern`, `new_cx`, and `analyze_patterns`.

Diagnostic helpers include `report_irrefutable_let_patterns`, `report_unreachable_pattern`, `find_fallback_pattern_typo`, `report_arm_reachability`, `report_non_exhaustive_match`, `joined_uncovered_patterns`, `collect_special_tys`, `report_adt_defined_here`, and `maybe_point_at_variant`.

## Control Flow
`check_match` constructs a visitor with typed arenas, visits the THIR root expression, then separately validates function or closure parameter patterns as irrefutable.

During expression visits, `ExprKind::Scope` updates the current HIR source, `ExprKind::If` labels the condition as the relevant let source, `ExprKind::Match` and `LoopMatch` call `check_match`, and `ExprKind::Let` calls `check_let`. Logical `&&` chains in let contexts are walked by `visit_land` and `visit_land_rhs` to lint single irrefutable let bindings in let chains.

`check_match` lowers every arm pattern into pattern-analysis form, runs `analyze_match`, reports unreachable arms depending on match source, then reports non-exhaustiveness if witnesses remain. Desugared sources such as for loops, try, and await get special handling to avoid duplicate or misleading diagnostics.

`check_let` distinguishes plain local bindings from `if let`/`while let`/`let else`. Plain `let` requires irrefutability; conditional lets lint if the pattern is irrefutable. `check_irrefutable_option_some` detects a specific likely mistake around `Some` destructuring.

`check_binding_is_irrefutable` analyzes a single-pattern match in an irrefutable context and emits `PatternNotCovered` with suggestions if witnesses remain.

## Dependencies
The file depends on THIR visitor APIs, THIR expression and pattern structures, HIR match source/desugaring data, `rustc_pattern_analysis` constructors and usefulness reports, type inference helpers, lint declarations, source-map utilities, and many diagnostics from `crate::errors`.

It depends on `TyCtxt::thir_body`, so it consumes the THIR built by `thir/cx`. It also uses `TypeckResults` and a `TypingEnv` to lower patterns for pattern analysis and to query copy-ness, inhabitance, visibility, and trait-related facts.

## Integration Points
This is the validation layer between THIR lowering and MIR construction. It uses `rustc_pattern_analysis` as the core usefulness/exhaustiveness engine but supplies rustc-specific typing, visibility, module, span, and lint context.

It integrates with lint infrastructure for `UNREACHABLE_PATTERNS`, `IRREFUTABLE_LET_PATTERNS`, and `BINDINGS_WITH_VARIANT_NAME`. It integrates with diagnostics for E0004 and pattern-not-covered errors.

The visitor relies on `ExprKind::Scope` nodes from expression lowering to recover accurate HIR ids for lint levels and diagnostics.

## Risks
Diagnostic correctness is span-sensitive. The file constructs spans for match braces, arm removal, let-else replacement, and suggestions by source-map operations; macro expansion or postfix match syntax can make these fragile.

The scrutinee validity heuristic in `is_known_valid_scrutinee` affects pattern-analysis assumptions for invalid data. Incorrect classification can change exhaustiveness behavior for dereferences, unions, and projections.

The at-pattern borrow conflict analysis intentionally supplements NLL. Missing cases here can accept invalid patterns; overly broad cases can reject valid patterns.

Typo detection for fallback pattern bindings scans crate items and imports. It has explicit guards for lint levels and path trimming because diagnostics may be skipped or produced across macro boundaries.

## Test and Build Signals
Relevant test signals include UI suites for match exhaustiveness, unreachable patterns, let-chain lints, `let else`, for-loop pattern refutability, never patterns, constants in patterns, enum variant name bindings, non-exhaustive enums, uninhabited types, guards, macros, and postfix match syntax.

Build failures are likely when THIR `ExprKind` or `PatKind`, HIR `MatchSource`, or pattern-analysis APIs change. Diagnostic test output changes are expected if span construction or witness formatting changes.
