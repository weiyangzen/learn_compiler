# Research: sources/llvm-project/llvm/utils/revert_checker.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/revert_checker.py`
- Purpose: detects commits that revert earlier commits “across” a given base ref, using commit-message heuristics and git ancestry checks.
- Key symbols/config: `_try_parse_reverts_from_commit_message()` extracts full SHA references, short `Revert <sha>` first-line forms, and `Reverts llvm/llvm-project#N`; `find_reverts()` is the main API; `Revert` namedtuple is the output model.
- Dependencies / risks / study notes: heavy dependency on git CLI behavior and commit-message conventions; PR-number-based detection lazily builds a PR-to-commit map with `_load_pr_commit_mappings()` and a configurable `max_pr_lookback`; false positives/negatives are explicitly expected for messy revert histories, but the ancestry checks filter obvious bad matches.
