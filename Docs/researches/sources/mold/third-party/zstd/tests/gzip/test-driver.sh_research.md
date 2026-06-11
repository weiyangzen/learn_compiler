# Research: sources/mold/third-party/zstd/tests/gzip/test-driver.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/test-driver.sh`
- Purpose: Automake test driver wrapper that runs a test script, captures logs/TRS metadata, colors console output, and maps exit codes to PASS/FAIL/SKIP/XFAIL/etc.
- Important symbols/configuration: mandatory options `--test-name`, `--log-file`, `--trs-file`; `expect_failure`, `color_tests`, `enable_hard_errors`; trap-based cleanup; result mapping on `estatus` including special handling for `99`.
- Dependencies/integration: invoked by Automake’s parallel test harness, not by individual tests directly; writes both human-readable `.log` and machine-readable `.trs`.
- Risks/study notes: central integration point for exit-code semantics. If test outcomes look wrong in CI, this file is the first place to inspect.
