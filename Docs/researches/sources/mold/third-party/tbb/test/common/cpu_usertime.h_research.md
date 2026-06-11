# Research: sources/mold/third-party/tbb/test/common/cpu_usertime.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/cpu_usertime.h`
- Purpose: platform-specific helper for measuring user CPU time and checking whether idle worker threads are spinning.
- Important symbols: `GetCPUUserTime()`, constants `WAITTIME` and `THRESHOLD`, and `TestCPUUserTime(nthreads, nactive)`.
- Dependencies/integration: uses `config.h`, `utils_report.h`, `utils.h`, `oneapi/tbb/tick_count.h`, plus OS APIs (`GetProcessTimes` on Windows, `getrusage` elsewhere). It is a scheduler-behavior diagnostic, not a general timing utility.
- Risks/study notes: comments explicitly admit Linux data is weak for whole-process worker accounting, so the test may trivially pass there. The logic estimates worker sleep behavior by comparing elapsed wall time and user CPU time after warm-up delays.
