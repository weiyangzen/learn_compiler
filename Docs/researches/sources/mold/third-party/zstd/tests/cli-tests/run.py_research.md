# Research: sources/mold/third-party/zstd/tests/cli-tests/run.py

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/run.py`
- Purpose: main CLI-test harness for zstd shell/script tests; discovers test files, prepares per-suite/per-test scratch dirs, runs subprocesses, and checks exit/stdout/stderr expectations.
- Key symbols/config: `ZSTD_SYMLINKS`, exclusion lists, `Options`, `TestCase`, `TestSuite`, `get_all_tests()`, `resolve_listed_tests()`, `run_tests()`, `setup_zstd_symlink_dir()`. Matching supports exact files, glob files, and `.exit`; `glob_diff()` adds an `...` wildcard line semantics.
- Dependencies/integration: uses filesystem layout under `tests/cli-tests`, injects `ZSTD_*` binary paths and `PATH`, strips ambient `ZSTD*` env vars for reproducibility, and creates a `bin/symlinks` directory used by symlink tests.
- Risks/study notes: `_check_output()` says missing expectation means output should be empty, but implementation marks it as “ignored!” and never checks emptiness; `ignore_name` is computed but unused; output diffing shells out to external `diff`.
