# Research: sources/rust-clippy/clippy_lints/src/cognitive_complexity.rs

## Purpose
This file implements `COGNITIVE_COMPLEXITY`, a restriction lint that counts simple branching and return patterns and reports functions exceeding a configured threshold. The lint documentation explicitly warns that this is not a true cognitive complexity measurement.

## Important APIs and Data Structures
- `CognitiveComplexity { limit: LimitStack }` stores the active threshold, including attribute overrides.
- `check` computes the score for a function, method, or closure body.
- `LateLintPass::check_fn` dispatches over functions and handles async function bodies.
- `check_attributes` and `check_attributes_post` push and pop `#[clippy::cognitive_complexity = ...]` style threshold overrides.

## Control Flow
`check_fn` skips test functions, unwraps async function bodies via `get_async_fn_body`, and calls `check`. The scoring walk starts at one, increments for `if`, multi-arm `match`, and match guards, and counts non-consecutive returns. Returns reduce the final score, with `Result`-returning functions receiving a different adjustment. If the score exceeds the active limit, the lint reports at the function name span or inferred closure header span.

## Dependencies
The file uses `clippy_config::Conf`, `LimitStack`, async body helpers, expression visitors, source span mapping, and diagnostics from `clippy_utils`. Rustc dependencies include HIR function kinds, bodies, declarations, attributes, spans, local def IDs, and type information.

## Integration Points
This is a standalone late lint pass registered with `impl_lint_pass!`. It integrates with Clippy configuration through `cognitive_complexity_threshold` and with lint attributes through the `LimitStack`.

## Risks
The metric is intentionally approximate and can mislead if treated as a precise maintainability measure. Closure span extraction depends on source text containing paired `|` delimiters. Async body extraction can fail, in which case the lint skips the function. Return-count adjustment can undercount unusual unreachable or macro-generated code.

## Test and Build Signals
Tests should cover threshold configuration, per-item attributes, closures, async functions, test-function suppression, `Result` return adjustment, guarded matches, consecutive returns, and expansion spans. Build signals include changes in HIR function kind APIs, async body representation, and attribute handling.
