# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-no-test_retry_attempts/test.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-no-test_retry_attempts/test.py`
Flaky test harness controlled by a persisted counter file. `# ALLOW_RETRIES: 8` is the important integrated-test keyword; the script succeeds only on the fourth execution by incrementing a file and exiting 1 until `num == 4`. Dependencies are `sys`/`os`; integration role is retry semantics across reruns. Risk/study note: state is externalized in the counter file, so cleanup is required for deterministic runs.
