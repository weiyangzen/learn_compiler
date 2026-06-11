# Research: sources/llvm-project/llvm/utils/filecheck_lint/filecheck_lint.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/filecheck_lint/filecheck_lint.py`
Purpose: Lints test files for near-miss FileCheck directive names by learning valid prefixes from `--check-prefix(es)` uses and comparing candidate directives with Levenshtein distance. Important pieces are `levenshtein`, `FileRange`, `Diagnostic`, `find_potential_directives`, `parse_custom_prefixes`, and `find_directive_typos`; integration is as a standalone checker over source/test files. Risks/study: the candidate regex intentionally overcaptures, edit-distance matching can be expensive on large files, and `CHECK-COUNT-*` is deliberately underhandled.
