# Research: sources/rust-clippy/clippy_lints/src/option_if_let_else.rs

## Purpose
Detects `if let`/`match` forms over `Option` and `Result` that can be expressed with `map_or` or `map_or_else`.

## Important APIs/Data Structures
Defines `OPTION_IF_LET_ELSE`, `OptionOccurrence`, `ConditionVisitor`, and `ReferenceVisitor`. Important helpers include `try_get_option_occurrence`, `detect_option_if_let_else`, `detect_option_match`, and `try_convert_match`.

## Control Flow
The pass skips macros and const contexts, detects eligible `if let` or two-arm `match` expressions, extracts the `Some`/`Ok` binding and fallback branch, validates closure movability and borrow safety, chooses eager or lazy fallback, and emits a method-call suggestion.

## Dependencies
Uses `clippy_utils::higher`, capture analysis, type coercion checks, `Sugg`, HIR visitors, lang items for `Result::Err`, and type/copy queries.

## Integration Points
Runs as a standalone `LateLintPass`. It does not share state with the operator module.

## Risks
The lint is deliberately conservative around captures, borrows, coercions, break/continue, and const contexts. Suggestions are marked maybe incorrect.

## Test/Build Signals
Tests should cover `Option`, `Result`, arm order, wildcard/None/Err fallback, `map_or` vs `map_or_else`, reference and mutable binding cases, capture conflicts, and const/macro exclusions.
