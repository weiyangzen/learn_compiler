# Research: sources/systemtap/testsuite/Makefile.am

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/Makefile.am`
- Automake source for the testsuite; defines DejaGnu-based `check`/`installcheck` behavior and test environment wiring.
- Important configuration: `AUTOMAKE_OPTIONS = dejagnu no-dist subdir-objects`, curated `all_slow_tests`, `RUNTEST` environment wrapper, install-tree paths (`SYSTEMTAP_RUNTIME`, `SYSTEMTAP_TAPSET`, etc.), Python substitutions, and cleanup rules.
- Integration role: standardizes how tests run against either build-tree or install-tree artifacts, with core dumps disabled and many env vars pinned for reproducibility.
- Risks/study notes: `all_slow_tests` ordering is performance-sensitive, and `RUNTEST` packs many environment overrides into one line, so small edits can change broad test behavior.
