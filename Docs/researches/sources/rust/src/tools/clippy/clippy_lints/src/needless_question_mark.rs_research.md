# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_question_mark.rs

## Purpose
Detects `Ok(x?)` and `Some(x?)` in return positions when the outer constructor and `?` do not change the type and can be replaced with `x`.

## Important APIs/data structures
The late lint `NEEDLESS_QUESTION_MARK` uses HIR `Call`, `Ret`, block bodies, and `MatchSource::TryDesugar` to recognize the lowered form of `?`.

## Control flow
`check_expr` handles explicit `return` expressions. `check_body` handles tail expressions, including async bodies wrapped in `DropTemps`. `check` verifies that the call is `Ok` or `Some`, its argument is a try-desugar match, the inner call is `Try::branch`, source contexts match, and the constructed expression type equals the inner expression type before emitting a multipart removal.

## Dependencies
Uses HIR resolution, lang items for `TryTraitBranch`, `Option::Some`, and `Result::Ok`, typeck expression types, and diagnostic span helpers.

## Integration points
Runs as a late expression/body lint and depends on compiler lowering details for the `?` operator.

## Risks
The lint intentionally avoids cases where `?` performs error conversion or type adaptation. Changes in try-desugar HIR shape could break matching.

## Test/build signals
Tests should cover explicit returns, tail returns, async blocks, `Option`, `Result`, type-changing `?`, macro contexts, and multipart rustfix.
