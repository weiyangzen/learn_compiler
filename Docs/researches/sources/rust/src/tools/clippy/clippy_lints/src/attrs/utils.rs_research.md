# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/utils.rs

## Purpose
This utility module supports the attribute lint family with shared lint-level parsing and relevance checks for HIR items.

## Important APIs/Data Structures
Public helpers include `is_word`, `is_lint_level`, `is_relevant_item`, `is_relevant_impl`, `is_relevant_trait`, `extract_clippy_lint`, and `namespace_and_lint`. Private helpers `is_relevant_block` and `is_relevant_expr` determine whether bodies contain meaningful code.

## Control Flow
Relevance functions inspect HIR item kinds and function bodies, ignoring bodies that are only panic/unreachable-style macro calls, empty returns, breaks, or item-only statements. Lint parsing helpers convert meta item paths into optional namespace and lint symbols.

## Dependencies
It depends on Clippy macro backtrace helpers, rustc AST meta items, rustc HIR item/expression APIs, lint `Level`, rustc typeck results, and symbols.

## Integration Points
`attrs/mod.rs` uses relevance helpers before running late `inline_always` checks, and `blanket_clippy_restriction_lints`/`useless_attribute` use lint-name parsing helpers.

## Risks
Relevance filtering is heuristic and can skip linting functions whose bodies are considered trivial. Macro backtrace behavior can affect panic/unreachable detection.

## Test/Build Signals
Tests should cover required/provided trait methods, impl methods, functions with panic-only bodies, return/break bodies, lint names with zero/one/two/many path segments, and Clippy namespace extraction.
