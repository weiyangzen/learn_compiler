# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics/expr.rs

## Purpose
`expr.rs` collects body-level diagnostics that depend on expression and pattern inference results. It checks missing record fields, match and let-pattern exhaustiveness, selected lints, unused must-use calls/results, trailing returns, and unnecessary `else` branches.

## Important APIs/Data Structures
- `BodyValidationDiagnostic` enumerates all emitted diagnostics: missing fields, `filter_map(...).next()` replacement, missing match arms, non-exhaustive let, trailing return, unnecessary else, and unused must-use.
- `BodyValidationDiagnostic::collect(db, owner, validate_lints)` is the main entrypoint.
- `ExprValidator` holds the owner, body, inference result, param environment, diagnostics sink, lint flag, and inference context.
- `FilterMapNextChecker` tracks iterator method IDs and previous receiver state for the `filter_map(...).next()` lint.
- `record_literal_missing_fields` and `record_pattern_missing_fields` are reusable helpers for record expressions and record patterns.

## Control Flow
Collection loads inference, the body, trait environment, and an `InferCtxt`, then walks expressions and patterns in the body. Expression traversal handles record literals, matches, calls, closures, if expressions, blocks, and unsafe blocks. Pattern traversal handles record-pattern missing fields.

Match validation checks scrutinee and pattern types, lowers patterns through `match_check::PatCtxt`, builds match arms for `rustc_pattern_analysis`, and reports formatted witnesses for non-exhaustive matches. Let-pattern validation applies the same usefulness machinery to a single irrefutable pattern candidate. Lint-only checks are gated by `validate_lints`.

Unused `must_use` examines direct calls and method calls, then checks `must_use` attributes on the callee or resulting ADT type. The trailing-return and unnecessary-else checks recursively inspect expression shape, using syntax sources only when needed for the else diagnostic.

## Dependencies
- `InferenceResult`, `Body`, expression/pattern IDs, and match-arm data provide typed body structure.
- `match_check` and `pat_analysis` provide pattern lowering and usefulness analysis.
- `typed_arena::Arena` owns deconstructed pattern nodes while computing usefulness.
- `hir_def` supplies attributes, lang items, callable IDs, containers, and resolver access.
- `display::HirDisplay` and `DisplayTarget` format uncovered pattern witnesses.

## Integration Points
- Re-exported by `diagnostics.rs` as `BodyValidationDiagnostic` and the two missing-field helpers.
- `MatchCheckCtx` is shared with `match_check` to avoid duplicating exhaustiveness logic.
- Record-field checks rely on variant resolution from inference, so unresolved or mismatched records do not emit this diagnostic.
- `FilterMapNextChecker` integrates with lang-item lookup for `Iterator::next` and trait items for `filter_map`.

## Risks
- Match diagnostics intentionally bail out on type errors, pattern-lowering errors, and subpattern mismatches to avoid false positives.
- Only implemented pattern constructors can participate in exhaustiveness; unsupported literal or slice forms may suppress diagnostics.
- `FilterMapNextChecker` tracks a previous method call linearly and can miss more complex expression shapes.
- Unnecessary-else detection depends on source syntax ancestry and only fires when the then branch diverges.
- Missing-field helpers skip unions and honor spread/default syntax, so changes in record semantics need synchronized updates.

## Test/Build Signals
- Build success verifies compatibility with inference, lang-item, pattern-analysis, and display APIs.
- Useful tests should cover missing record fields, exhaustive and non-exhaustive matches, let-pattern exhaustiveness, `filter_map(...).next()`, must-use messages, trailing returns, and diverging-then unnecessary else cases.
- The `validate_lints` flag should be tested both enabled and disabled because several diagnostics are lint-only.
