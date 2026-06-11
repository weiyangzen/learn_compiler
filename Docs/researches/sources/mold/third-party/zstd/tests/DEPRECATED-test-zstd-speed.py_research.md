# Research: sources/mold/third-party/zstd/tests/DEPRECATED-test-zstd-speed.py

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/DEPRECATED-test-zstd-speed.py`
Purpose: deprecated benchmark automation that polls branches, rebuilds variants, compares speed/ratio history, and emails regressions. Key symbols/config: shell-heavy `execute()`, git helpers, `benchmark_and_compare()`, persistent per-branch commit/result files, many CLI args. Dependencies: git, make, mutt/mail, gcc/clang, OS load average, shell commands. Integration: legacy CI/perf workflow outside the core build. Risks/study notes: header already flags deprecation and filename-with-spaces limitation; uses `shell=True`, destructive `git checkout -- .`, and branch polling loops, so it is operationally fragile.
