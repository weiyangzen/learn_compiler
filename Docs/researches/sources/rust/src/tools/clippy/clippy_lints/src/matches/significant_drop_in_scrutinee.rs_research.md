# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/significant_drop_in_scrutinee.rs

## Purpose
Detects match, if-let, and while-let scrutinees whose temporaries have `#[clippy::has_significant_drop]` or whose arms create significant-drop values that make the scrutinee lifetime surprising.

## Important APIs/Data Structures
Exports `check_match`, `check_if_let`, and `check_while_let` through a private `check` core. Internal structures include `Suggestion`, `SigDropChecker`, `SigDropHolder`, `SigDropHelper`, `FoundSigDrop`, and `ArmSigDropHelper` visitors.

## Control Flow
The lint ignores allowed spans, analyzes scrutinee expression types and call chains, tracks borrowed regions and reference peeling, looks for significant-drop holders using HIR visitors, then emits a diagnostic with either a direct `let` extraction suggestion or a note when a safe suggestion cannot be built. It separately scans arm bodies for lock-like significant drops that make the scrutinee lifetime more dangerous.

## Dependencies
Uses `clippy_utils` source snippets, significant-drop attribute lookup, copy/type helpers, late-bound region walking, rustc HIR visitors, `Ty` traversal, `FxHashSet`/`FxIndexSet`, and lint allowance APIs.

## Integration Points
Called early from `Matches::check_expr` for `MatchSource::Normal`, `ForLoopDesugar`, `IfLet`, and `WhileLet`, including expansion-aware contexts. It integrates with user annotations via `clippy::has_significant_drop` and with diagnostics that preserve indentation.

## Risks
Type/lifetime analysis is intentionally conservative and can miss complex temporary chains or withhold suggestions. False positives are sensitive because the lint warns about lock lifetime and deadlock patterns, so span and drop-order reasoning must remain exact.

## Test/Build Signals
Needs UI tests for mutex guards, nested method calls, copied types, explicit references, significant-drop values in arms, allowed lint attributes, and formatting of extraction suggestions. Build failures tend to come from rustc HIR/type visitor API churn.
