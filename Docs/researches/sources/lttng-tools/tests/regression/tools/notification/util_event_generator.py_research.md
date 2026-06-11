# Research: sources/lttng-tools/tests/regression/tools/notification/util_event_generator.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/notification/util_event_generator.py`
- Purpose: generic signal-controlled event generator process for notification tests across kernel tracepoints, syscalls, userspace probes, and UST apps.
- Important symbols: `event_generator()`, signal handlers `SIGUSR1`/`SIGUSR2`, generator backends (`generate_filter_events`, `generate_syscalls`, `generate_userspace_probe_testapp`, `generate_userspace_testapp`), and env-overridable binary paths.
- Dependencies: `taskset`, `/proc/lttng-test-filter-event`, test binaries under `utils/testapp`, and `lttngtest.online_cpus()`.
- Integration role: long-lived helper process that can be suspended/resumed by tests to control when notifications fire.
- Risks: default arguments use mutable lists; `generate_syscalls()` prints args and references `p.returncode` in an error path where `p` is undefined; state-machine naming (`run`) is not obvious on first read.
- Study note: for userspace-probe ELF tests, it intentionally bypasses the libtool wrapper to keep the instrumented inode stable.
