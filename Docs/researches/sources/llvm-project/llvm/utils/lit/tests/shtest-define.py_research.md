# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-define.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-define.py`
Large end-to-end test suite for `DEFINE:` and `REDEFINE:` integrated-test directives. It bootstraps helper substitutions to run many fixture files, records available tests, covers syntax errors, redefinition/ambiguity protection, recursive substitution limits, local-vs-global substitution isolation, whitespace/escaping, and finally diffs expected vs actually run tests. Integration role is the full DEFINE/REDEFINE feature contract. Risk/study note: the file intentionally uses DEFINE/REDEFINE to test DEFINE/REDEFINE, so substitution ordering is critical.
