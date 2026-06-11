# Research: sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_complex.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_complex.py`
Purpose: brute-force long regression over 3-producer Cartesian products of ring-buffer testpoints, validating that session destruction and final trace consumption do not hang under complex stalled-buffer states. It tests both discard and overwrite record-loss modes in parallel via `multiprocessing`.
Study notes: important symbols are `all_testpoints`, `run_test`, `Result`, and the long-test gate `lttngtest._Environment.run_long_regression_tests()`. Risks are high runtime/resource cost, asynchronous callback complexity, and the assumption that “impossible” scenarios manifest as `TimeoutExpired`.
