# Research: sources/lttng-tools/tests/regression/tools/live/test_per_application_leaks.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/test_per_application_leaks.py`
- Purpose: regression test for leaked `/dev/shm/shm-ust-consumer*` file descriptors in consumerd, especially when relayd dies before apps start.
- Important symbols: `get_consumerd_pid()`, `count_process_dev_shm_fds()`, `count_dev_shm_fds()`, and `test_fd_leak()`.
- Dependencies: `/proc/<pid>/fd`, `pgrep`, relayd/sessiond, and live UST sessions.
- Integration role: watches consumerd-side resource cleanup across session start, repeated application launches, relayd death, and session destroy.
- Risks: post-destroy wait loop is intentionally unbounded; relies on process-name matching and `/proc` symlink targets; `PerPID` case is skipped for steady-state leak checking because reclamation timing is nondeterministic.
- Study note: the baseline comparison is “post-start equals post-destroy”, not “zero FDs”.
