# Research: sources/rust/src/tools/clippy/clippy_lints/src/cognitive_complexity.rs

## Purpose
This file implements the restriction lint `COGNITIVE_COMPLEXITY`, counting simple control-flow features as a rough complexity signal and warning above a configured threshold.

## Important APIs/data structures
`CognitiveComplexity { limit: LimitStack }` stores a threshold that can be overridden by attributes. The core `check` method counts `if`, multi-arm `match`, match guards, and returns. It uses `LimitStack` for nested attribute configuration.

## Control flow
`check_fn` skips test functions, unwraps async function bodies when needed, and delegates to `check`. The checker walks expressions without closures, starts complexity at one, increments for branching constructs and guards, and subtracts some return-count weight depending on whether the return type is `Result`. If the score exceeds the limit, it lints the function or closure header span.

## Dependencies
It depends on Clippy config, expression visitors, async body extraction, rustc HIR function kinds, attributes, spans, local def IDs, and diagnostics.

## Integration points
The lint is a normal late function lint with attribute push/pop hooks for per-item threshold control.

## Risks
The lint documentation explicitly says it is not a true cognitive complexity measurement. Closure span recovery depends on source text around `|...|`. Return adjustment is heuristic.

## Test/build signals
Tests should cover threshold config, attribute overrides, async functions, closures, test-function suppression, matches with guards, repeated returns, and span accuracy.
