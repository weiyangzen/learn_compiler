# Research: sources/mold/third-party/zstd/tests/rateLimiter.py

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/rateLimiter.py`
- Purpose: tiny stdin->stdout throttling utility used as a `pv`-like rate limiter in tests.
- Important symbols/configuration: interprets `sys.argv[1]` as MB/s; computes `to_read` from elapsed wall-clock time with a 1 MiB cap; ignores `KeyboardInterrupt` and `BrokenPipeError`.
- Dependencies/integration: standard-library only (`sys`, `time`); intended as an auxiliary test pipe component.
- Risks/study notes: it does not “catch up” after blocking, as the header notes, so throughput is conservative rather than exact. No argument validation is present.
