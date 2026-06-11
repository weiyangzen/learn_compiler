# Research: sources/lttng-tools/tests/regression/tools/channel/test_channel_allocation_policy_per_cpu.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/channel/test_channel_allocation_policy_per_cpu.py`
- Focused test for `--buffer-allocation=per-cpu`, specifically that `cpu_id` is implicitly present and cannot be added again.
- Creates a UST session/channel through `lttngtest`, then expects `add_context(CPUidContextType())` to fail with a specific error string.
- Integration role is narrow behavioral coverage of the new allocation policy semantics.
- Risks/study notes: like the per-channel test, it relies on a global `tap` inside `make_ust_per_cpu_buffers_or_fail()` and uses unconditional `session.destroy()` in `finally`, creating hidden coupling to module globals.
