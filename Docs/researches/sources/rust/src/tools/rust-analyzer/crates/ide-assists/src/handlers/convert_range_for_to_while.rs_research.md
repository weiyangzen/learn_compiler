# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_range_for_to_while.rs

## Purpose
Implements `convert_range_for_to_while`, replacing `for i in start..end` style loops with an explicit mutable counter and `while` or `loop` expression.

## Important APIs/Data Structures
The main function identifies an `ast::ForExpr` at a `for` token and requires an identifier pattern. `extract_range` recognizes range expressions, parenthesized ranges, inclusive ranges, open-ended ranges, and `.step_by(step)` method calls. `process_loop_body` inserts the increment expression and rewrites relevant `continue` expressions. `collect_continue_to` recursively gathers continues that target the converted loop.

## Control Flow
After validating the loop and range, the assist inserts `let mut name = start;` before the loop. It replaces the `for ... in iterable` header with either `while name < end`, `while name <= end`, or `loop` for open-ended ranges. It appends `name += step;` before the closing brace. If the body contains continues that would skip the increment, the body statements are wrapped in a labeled block `'cont: { ... }`, and matching continues are rewritten to `break 'cont`.

## Dependencies
The handler uses `itertools::Itertools` for collecting the `step_by` argument, syntax range/token utilities, loop-body traits, `previous_non_trivia_token`, `AstNodeEdit`, and `SyntaxEditor`. It is syntactic and does not use HIR type checking.

## Integration Points
The assist is registered as `AssistId::refactor("convert_range_for_to_while")`. It edits only the current file and uses the syntax factory to build the let statement, while/loop header, binary comparison, assignment increment, labels, and break expressions.

## Risks
The conversion models positive increasing ranges only; descending ranges or runtime `step_by(0)` semantics are not specially handled. Identifier patterns are required, so tuple or wildcard loop patterns are unsupported. Continue rewriting is subtle around nested loops and labels; incorrect collection would either skip increments or rewrite continues that should remain targeted at inner loops.

## Test/Build Signals
Tests cover bounded ranges, open-ended ranges, mutable bindings, loop labels, unlabeled and labeled continues inside nested loops, `.step_by(2)`, and rejection of non-range iterables. These tests provide the main signal that control-flow preservation works for the supported surface.
