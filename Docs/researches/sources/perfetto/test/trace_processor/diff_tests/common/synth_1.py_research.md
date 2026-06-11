# Research: sources/perfetto/test/trace_processor/diff_tests/common/synth_1.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/common/synth_1.py`
- Purpose: minimal synthetic trace generator with processes, a thread, sched switches, and CPU frequency changes.
- Important symbols/configuration: creates process tree entries for PIDs `1`, `2`, `4`, thread `3`; emits ftrace packets on CPUs `0` and `1`.
- Dependencies/integration: directly uses `synth_common.create_trace()` and writes serialized trace bytes to stdout for diff tests.
- Risks/study notes: useful as a compact example of `synth_common` usage and packet ordering; no extra metadata or validation logic is embedded.
