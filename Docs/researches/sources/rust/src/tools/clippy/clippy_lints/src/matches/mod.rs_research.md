# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/mod.rs

## Purpose
Defines the Clippy `Matches` late lint pass, declares the match-related lint constants, stores pass configuration, and dispatches match, if-let, while-let, local-let, and pattern events to the specialized modules in this folder.

## Important APIs/Data Structures
`Matches { msrv, infallible_destructuring_match_linted }`, `Matches::new`, the `impl_lint_pass!(Matches => [...])` registration, `LateLintPass::check_expr`, `check_local`, `check_pat`, plus helpers `contains_cfg_arm` and `pat_contains_disallowed_or`.

## Control Flow
`check_expr` first skips most external macro expansions, then splits normal `ExprKind::Match`, higher-level `IfLet`, `WhileLet`, and generic expression cases. Normal matches run scrutinee lifetime checks, collapsible-match logic, macro/cfg/const/MSRV gates, same-arm, single-match, enum wildcard, needless-match, redundant-guard, manual-map/filter/unwrap, and ref-pattern checks. `check_local` records infallible destructuring matches so the single-binding lint does not double-report. `check_pat` delegates struct rest-pattern checks.

## Dependencies
Depends on `clippy_config::Conf`, `clippy_utils` expansion/source/MSRV helpers, HIR match/let/pattern types, `LateContext`, and every sibling module declared at the top of the file.

## Integration Points
This is the central integration point between rustc late lint callbacks and the per-lint implementations. It enforces shared policy: cfg arms suppress many arm-comparison lints, const contexts suppress method-style manual simplifications, and MSRV controls suggestions that require `matches!` or nested or-pattern support.

## Risks
Dispatcher ordering matters because some lints can produce overlapping diagnostics. Macro/cfg/span-context handling is conservative; a bad gate can either miss lint opportunities or emit suggestions on code that cannot be rewritten safely.

## Test/Build Signals
Signals are Clippy UI tests for every declared lint, especially cases involving `#[cfg]` arms, macro expansions, const contexts, `matches!` expansions, and interactions between `infallible_destructuring_match` and `match_single_binding`. Build coverage requires rustc private HIR APIs to remain compatible.
