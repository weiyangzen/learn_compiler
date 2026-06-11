# Research: sources/lttng-tools/tests/regression/tools/live/test_high_latency.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/test_high_latency.py`
- Purpose: regression test for hangs when recreating live sessions after destroying one in a high-latency multi-user setup.
- Important symbols: `create_interfaces()`, `set_delay()`, `time_function()`, and `test()` which uses two network namespaces and `tc netem delay`.
- Dependencies: root, Python 3.12 `os.setns()`/`os.unshare()`, `ip`, `tc`, destructive-test permission, relayd/sessiond launch internals, and dummy-user support.
- Integration role: injects real network latency between sessiond and relayd to reproduce a timing-sensitive destroy/recreate bug.
- Risks: directly mutates `test_env._relayd` and `test_env._sessiond`; namespace switching in-process is fragile; `kwargs=dict()` default is mutable; cleanup exceptions from context managers can obscure original failures.
- Study note: command-time assertions are the core outcome, not trace correctness.
