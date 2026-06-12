# Research: sources/rust/src/librustdoc/passes/lint/unescaped_backticks.rs

## Purpose
This lint detects stray unescaped backticks in rustdoc markdown, then suggests either inserting a missing inline-code delimiter or escaping the literal backtick.

## Important APIs/Data Structures
`visit_item` is the lint entry point. `Element` tracks a markdown element's byte range, suggestible text ranges, a found stray backtick, and any suspicious previous inline-code guess. `PrevCodeGuess` models a likely missing start or end delimiter. Helpers include `guess_start_of_code`, `guess_end_of_code`, `clamp_start`, `clamp_end`, and `suggest_insertion`.

## Control Flow
The parser is built with a broken-link callback based on item link names so link replacement mirrors rustdoc behavior. During markdown traversal, start/end events push and pop `Element` state. Inline code events can create a guess that a previous code span consumed too much or started too late. Text events identify an unescaped single backtick and record ranges where suggestions may safely be inserted. On element end, the lint emits suggestions for plausible missing delimiters and always offers escaping the literal backtick.

## Dependencies
The file depends on pulldown-cmark offsets, rustdoc markdown options, item link-name lookup, `source_span_for_markdown_range`, and rustc lint diagnostics.

## Integration Points
It is part of rustdoc's lint pass set and emits `UNESCAPED_BACKTICKS` on the item's `HirId`. It degrades to contextual help when source spans cannot be recovered.

## Risks
Heuristics for code-span boundaries may be wrong for unusual prose or punctuation. The code assumes at most one unescaped backtick per markdown element. Byte indexing requires parser offsets and string slicing to remain aligned.

## Test/Build Signals
No unit tests are defined here. Behavior is expected to be validated through rustdoc UI lint tests and compile-time coverage.
