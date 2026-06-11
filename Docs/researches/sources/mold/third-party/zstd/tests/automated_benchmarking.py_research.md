# Research: sources/mold/third-party/zstd/tests/automated_benchmarking.py

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/automated_benchmarking.py`
Purpose: newer automation for benchmarking release/current/PR builds and surfacing regressions. Key symbols/config: GitHub API polling, build descriptors, `clone_and_build()`, per-level/file benchmark comparison, optional dictionary mode, continuous loop. Dependencies: `urllib.request`, git/make via subprocess/`os.system`, local benchmark corpus. Integration: perf monitoring script for PRs or current checkout. Risks/study notes: visible correctness issues include `frequenc` typo in `onetime` mode and `get_regressions_dictionary()` returning inside the loop after the first level; build/clone steps rely on shell commands and no cleanup isolation.
