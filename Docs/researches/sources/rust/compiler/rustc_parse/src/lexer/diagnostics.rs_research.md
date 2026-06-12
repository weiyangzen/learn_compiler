# Research: sources/rust/compiler/rustc_parse/src/lexer/diagnostics.rs

## Purpose
This file contains delimiter-focused diagnostic helpers for token-tree lexing. It tracks delimiter state, identifies suspicious brace mismatches, reports missing opening delimiters for unmatched closers, and converts collected unmatched delimiters into structured parser diagnostics.

## Important APIs/Data Structures
- `TokenTreeDiagInfo` stores diagnostic state accumulated while token trees are lexed:
  - `open_delimiters`: stack of currently open delimiters and spans.
  - `unmatched_delims`: collected `UnmatchedDelim` records from lexer token-tree parsing.
  - `last_unclosed_found_span`: EOF recovery marker for mismatched braces.
  - `empty_block_spans`: spans for empty blocks that may have been auto-inserted.
  - `matching_block_spans`: paired brace spans used for indentation-based mismatch hints.
- `same_indentation_level` compares source margins of two spans through the `SourceMap`.
- `report_missing_open_delim` mutates a diagnostic and prunes unmatched delimiters that can be explained as a missing `(` or `[`.
- `report_suspicious_mismatch_block` adds labels for suspicious brace pairs with inconsistent indentation or, as fallback, for the last correctly matched block.
- `make_errors_for_mismatched_closing_delims` converts `UnmatchedDelim` values into `MismatchedClosingDelimiter` diagnostics.

## Control Flow
During token-tree lexing, the lexer updates `TokenTreeDiagInfo` as delimiters open, close, match, or fail to match. When an error is being constructed, `report_missing_open_delim` scans `unmatched_delims`, labels the nearest open delimiter if available, labels the unmatched closer as missing an opener, removes handled entries, and reports whether it added that explanation.

For suspicious braces, `report_suspicious_mismatch_block` builds spans from matching brace pairs, annotates whether each pair has equal indentation, sorts by start position, and marks inner mismatches as covered when an outer block is well-indented. It then reports the innermost still-suspicious block and optionally an empty block inside it. If no suspicious block remains, it may label the last properly closed parent block.

At the end or failure of lexing, `make_errors_for_mismatched_closing_delims` skips EOF-only recovery entries, builds span lists from the found closer plus optional unclosed opener, formats the found closing delimiter using `pprust::token_kind_to_string`, and creates `MismatchedClosingDelimiter` diagnostics through the parse session.

## Dependencies
- Depends on `rustc_ast::token::Delimiter` for delimiter classification.
- Depends on `rustc_errors::Diag` to add labels to in-progress diagnostics.
- Depends on `rustc_session::parse::ParseSess` to create final diagnostics.
- Depends on `rustc_span::Span` and `rustc_span::source_map::SourceMap` for span manipulation and indentation margins.
- Depends on sibling `UnmatchedDelim` from `lexer/mod.rs`.
- Depends on `crate::errors::MismatchedClosingDelimiter` and `crate::pprust` for structured diagnostic construction and delimiter display.

## Integration Points
- `lexer/mod.rs` imports `make_errors_for_mismatched_closing_delims` and stores `TokenTreeDiagInfo` inside `Lexer`.
- `lexer/tokentrees.rs` is the expected producer/consumer of most delimiter tracking fields and helper calls.
- `errors.rs` defines the final `MismatchedClosingDelimiter` diagnostic emitted from this helper layer.
- Source-map indentation margins allow diagnostics to prefer human-friendly hints about likely misplaced braces.

## Risks
- The indentation heuristic is intentionally best-effort. Overzealous labels could point at the wrong brace in generated, formatted, or macro-heavy code.
- `report_missing_open_delim` mutates `unmatched_delims` with `retain`; callers must account for handled entries being removed.
- EOF entries use `found_delim = None` and are skipped here because other paths emit unclosed delimiter errors. Treating them as normal mismatches would duplicate diagnostics.
- The suspicious-block algorithm is quadratic over matched spans. It is acceptable on the error path but should not move into normal lexing hot paths.

## Test/Build Signals
- Compile signal is tight coupling with `UnmatchedDelim` fields and `MismatchedClosingDelimiter` constructor fields.
- UI tests for mismatched parentheses, brackets, braces, EOF recovery, indentation-sensitive brace mistakes, and empty editor-inserted blocks should verify label placement.
- Regression tests should include cases where unmatched closers are `)` or `]` after `{`, because those trigger the missing-opener help path.
