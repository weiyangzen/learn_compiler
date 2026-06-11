# Research: sources/lttng-tools/tests/regression/tools/health/test_health.sh

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/health/test_health.sh`
- Purpose: orchestration script for health-failure/stall scenarios across sessiond, consumerd, and relayd threads.
- Important symbols/config: `THREAD`, `ERROR_STRING`, `TEST_CONSUMERD`, `TEST_RELAYD`, `SLEEP_TIME`, `HEALTH_CHECK_BIN`, and `report_errors()/test_health()`.
- Dependencies: `utils.sh` harness helpers, `LD_PRELOAD`ed testpoint library, environment variables consumed by `health_fail.c`/`health_stall.c`, and the `health_check` binary.
- Integration role: end-to-end test driver verifying daemon health reporting under injected faults.
- Risks: several TODO-covered threads are intentionally untested; many checks are grep-based string matches, so message wording is effectively part of the test ABI; teardown tolerates some daemon failures, which can hide cleanup issues.
- Study note: `LTTNG_NETWORK_SOCKET_TIMEOUT=5` is reduced specifically to make relayd health detection happen faster.
