# Research: sources/rustfmt/src/visitor.rs

## Purpose
This module contains `FmtVisitor`, the central AST visitor that walks parsed Rust items/statements/blocks and builds formatted output. It also defines `SnippetProvider`, which maps rustc spans back to source text for comment preservation, skipped ranges, and fallback snippets.

## Important APIs/Data Structures
- `SnippetProvider` owns an `Arc<String>` plus byte offsets and exposes `span_to_snippet`, `entire_snippet`, `start_pos`, and `end_pos`.
- `FmtVisitor` holds formatting state: buffer, `last_pos`, current `block_indent`, config, snippet provider, report, skipped ranges, macro failure flag, and skip context.
- Core methods include `shape`, `visit_stmt`, `visit_block`, `trim_spaces_after_opening_brace`, context helpers, missing-snippet formatting, skip handling, item/macro visits, and block closure logic.
- The `Drop` implementation propagates macro rewrite failures back to a parent `RewriteContext`.

## Control Flow
The visitor advances through AST spans while maintaining `last_pos`. For each statement or block, it preserves out-of-range snippets, handles empty statements, delegates items/macros/normal statements to rewrite implementations, pushes skipped source when attributes request it, and formats missing text/comments between spans. Blocks adjust indentation, emit braces, visit inner attributes and statements, optionally add a semicolon, then close with comment-aware indentation.

## Dependencies
This file depends on rustc AST visitation, spans, comments, attributes, config, coverage transformation, item/macro/module formatting, parser session data, `RewriteContext`, `Shape`/`Indent`, skip logic, source-map utilities, statement rewriting, and report/error types.

## Integration Points
`FmtVisitor` is the main integration point between parsed syntax, rewrite implementations, source snippets, configuration, and final formatted buffers. Session-level formatting constructs visitors to produce file output and collect warnings/errors.

## Risks
`last_pos` and span arithmetic are high risk because they determine whether comments and unformatted snippets are preserved exactly once. Skip handling, macro formatting failures, selected-line formatting, and block indentation all mutate shared visitor state. Rustc AST changes can require new visit branches to avoid dropped syntax.

## Test/Build Signals
System formatting fixtures, coverage fixtures, macro tests, selected-line tests, skip tests, and rustfmt self-tests are the main behavioral signals. Compiler errors indicate rustc AST API drift; fixture diffs usually expose incorrect traversal, indentation, or comment preservation.
