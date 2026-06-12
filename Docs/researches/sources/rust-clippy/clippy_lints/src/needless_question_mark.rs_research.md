# Research: sources/rust-clippy/clippy_lints/src/needless_question_mark.rs

## Purpose
Detects return-position `Ok(x?)` or `Some(x?)` where the wrapper and `?` operator are redundant because `x` already has the surrounding return type.

## Important APIs/Data Structures
Defines `NEEDLESS_QUESTION_MARK`. `check` matches HIR constructors for `Option::Some` and `Result::Ok`, plus `MatchSource::TryDesugar` and `Try::branch` desugaring.

## Control Flow
`check_expr` handles explicit `return` expressions. `check_body` handles tail expressions, including async-body `DropTemps` wrapping. `check` verifies the constructor, the inner try-desugared match, span hygiene, and exact type equality between the full expression and inner expression before emitting a multipart removal suggestion.

## Dependencies
Uses HIR body/block/expression nodes, `MaybeQPath`, lang item lookup, constructor resolution, typeck result types, and rustc diagnostic applicability.

## Integration Points
Sensitive to rustc's HIR representation of `?`, so it integrates tightly with compiler desugaring conventions.

## Risks
The lint intentionally avoids cases requiring error conversion via `From`. HIR desugaring changes can break detection. Exact type equality may miss equivalent-looking cases.

## Test/Build Signals
UI/rustfix tests should include `Option`, `Result`, explicit returns, closure/body tails, async functions, conversion-needed errors, macros, and non-return positions.
